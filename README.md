小米云服务便签页面打开在浏览器控制台粘贴进去即可批量下载便签内容
(async () => {
  const baseUrl = "https://i.mi.com/note/full/page";

  let currentTs = Date.now();
  let allNotes = [];

  const MAX_PAGES = 200;      // 防死循环
  const RETRY_LIMIT = 3;      // 重试次数
  const DELAY = 300;          // 请求间隔（ms）

  let page = 0;
  let lastSyncTag = null;

  const sleep = (ms) => new Promise(r => setTimeout(r, ms));

  async function fetchPage(ts, retry = 0) {
    try {
      const res = await fetch(`${baseUrl}?ts=${ts}&limit=200`, {
        credentials: "include"
      });

      const data = await res.json();
      return data;
    } catch (err) {
      if (retry < RETRY_LIMIT) {
        console.warn(`⚠️ 请求失败，重试 ${retry + 1}/${RETRY_LIMIT}`);
        await sleep(500);
        return fetchPage(ts, retry + 1);
      }
      throw err;
    }
  }

  console.log("🚀 开始导出笔记...");

  while (page < MAX_PAGES) {
    page++;

    const data = await fetchPage(currentTs);

    if (data.code !== 0) {
      console.warn("❌ 接口返回异常，停止：", data);
      break;
    }

    const entries = data.data?.entries || [];

    if (!entries.length) {
      console.log("📭 没有更多数据");
      break;
    }

    entries.forEach(note => {
      const content = (note.snippet || "")
        .replace(/<\/?text[^>]*>/g, "")
        .trim();

      allNotes.push({
        title: note.subject || "无标题",
        content,
        date: new Date(note.createDate).toLocaleString()
      });
    });

    console.log(`📄 第 ${page} 页完成，累计 ${allNotes.length} 条`);

    if (data.data?.lastPage) {
      console.log("🏁 到达最后一页");
      break;
    }

    const syncTag = parseInt(data.data?.syncTag);

    // 防止 syncTag 不变导致死循环
    if (syncTag && syncTag === lastSyncTag) {
      console.warn("⚠️ syncTag 未变化，停止避免死循环");
      break;
    }

    if (syncTag) {
      currentTs = syncTag;
      lastSyncTag = syncTag;
    } else {
      currentTs += 139; // fallback
    }

    await sleep(DELAY);
  }

  console.log(`✅ 导出完成，共 ${allNotes.length} 条`);

  console.table(allNotes);

  // 下载 JSON
  const blob = new Blob(
    [JSON.stringify(allNotes, null, 2)],
    { type: "application/json" }
  );

  const a = document.createElement("a");
  a.href = URL.createObjectURL(blob);
  a.download = `xiaomi_notes_${Date.now()}.json`;
  a.click();

  console.log("📦 文件已生成");
})();

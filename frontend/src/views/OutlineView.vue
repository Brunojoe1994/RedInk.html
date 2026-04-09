@@ -154,10 +154,31 @@ let saveTimer: number | null = null
 * 当大纲内容发生变化时，自动更新到后端
 */
const autoSaveOutline = async () => {
  // 如果没有 recordId，说明还未创建历史记录，无法自动保存
  if (!store.recordId) {
    console.warn('未找到历史记录ID，无法自动保存')
    return

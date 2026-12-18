# FamilyRM · 家庭資產 RM 平台

屋企人資產管理查看平台，只供查看，唔會改 Google Sheet 資料。介面扮銀行核心系統 terminal（teal 頂欄、TRX ID / BIZ Date、藍色分頁、深藍執行掣、底部狀態列）。

## 用法
1. Google Sheet 設定 Share → Anyone with the link → Viewer
2. 第一次開 app 貼上分享連結（連結只存喺嗰部機 localStorage，唔入 GitHub）
3. 自動讀「工作表1」（資產明細）同「分析表」（每人總覽）兩個分頁
4. 頂部掣揀客戶（全部 + 表入面每個所有人），入客戶頁睇 statement
5. 撳「儲存 statement 為圖片」出 PNG，可直接 share 去 WhatsApp

## Sheet 欄位
- 工作表1：所有人 / 開始日期 / 到期日 / 銀行 / 類型 / 賬號 / 貨幣 / 初始金額 / 當前金額 / 大約港幣 / 預計利潤 / 本金
- 分析表：所有人 / 投資年期 / 最後到期日 / 本金 / 總利息 / 總數（讀唔到會自動用工作表1 計）

## 私隱
- 賬號只顯示尾 4 位（畫面同匯出圖片都係）
- 隱藏金額掣：畫面所有金額變 ***；匯出圖片會顯示金額，傳送前請確認收件人
- 未連接前顯示示範假資料

## 匯率
- 美元資產按 1Q Bank 基本匯率（Basic rate）換算大約港幣
- GitHub Actions（`.github/workflows/fx-rate.yml`）平日每小時抓取匯率寫入 `rate.json`，app 自動讀取
- 亦可手動輸入匯率覆蓋自動匯率；清除手動即回復自動

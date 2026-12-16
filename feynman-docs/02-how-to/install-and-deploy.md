# [FEYN-01.2.2] Cách cài đặt và đồng bộ gói kỹ năng

- **Mã tài liệu:** FEYN-01
- **Mã phân mục:** FEYN-01.2.2
- **Tác giả:** p1rkr41n
- **Ngày cập nhật:** 2026-12-16

## 1. Điều kiện tiên quyết

Thư mục nguồn gói kỹ năng tại `E:\Downloads\logmon\feynman\skills\feynman` phải sẵn có trên máy trạm (gồm đủ 29 tệp theo cấu trúc quy định tại [tham chiếu cấu trúc tệp gói](../03-reference/workspace-artifacts.md)), kèm PowerShell 5.1 trở lên để thực thi sao chép và đối chiếu hàm băm SHA-256.

## 2. Cài đặt ở phạm vi toàn cục hoặc riêng từng workspace

Tùy theo nhu cầu dùng chung cho mọi dự án trên Antigravity hay cô lập riêng trong một dự án cụ thể, bộ tệp kỹ năng được triển khai theo một trong hai nhánh dưới đây.

### 2.1. Cài đặt toàn cục cho mọi workspace

Khi gói kỹ năng cần có hiệu lực xuyên suốt mọi workspace trên máy người dùng, toàn bộ 29 tệp nguồn được người vận hành sao chép sạch vào `$env:USERPROFILE\.gemini\config\skills\feynman`:

```powershell
$src = "E:\Downloads\logmon\feynman\skills\feynman"
$dst = "$env:USERPROFILE\.gemini\config\skills\feynman"
New-Item -ItemType Directory -Force -Path (Split-Path $dst -Parent) | Out-Null
if (Test-Path $dst) { Remove-Item -Recurse -Force $dst }
Copy-Item -Recurse -Force $src $dst
```

Thư mục đích cũ được xóa trước khi sao chép lại nhằm loại bỏ hoàn toàn các tệp dư thừa từ phiên bản trước để gói đích khớp chính xác 29 tệp của bản nguồn.

### 2.2. Cài đặt cô lập cho một workspace cụ thể

Khi chỉ muốn kích hoạt kỹ năng bên trong một dự án xác định (thay `<WORKSPACE_DIR>` bằng đường dẫn workspace đích, chẳng hạn một dự án phân tích đặc tả riêng), gói kỹ năng được sao chép vào thư mục con `.agents\skills\feynman` của workspace đó:

```powershell
$src = "E:\Downloads\logmon\feynman\skills\feynman"
$dst = "<WORKSPACE_DIR>\.agents\skills\feynman"
New-Item -ItemType Directory -Force -Path (Split-Path $dst -Parent) | Out-Null
if (Test-Path $dst) { Remove-Item -Recurse -Force $dst }
Copy-Item -Recurse -Force $src $dst
```

## 3. Kiểm chứng đồng bộ SHA-256 sau khi cài đặt hoặc nâng cấp

Sau khi hoàn tất sao chép ở bước `2.1.` hoặc `2.2.`, hàm băm SHA-256 của toàn bộ tệp giữa thư mục nguồn và thư mục đích (`$dst`) được người vận hành đối chiếu tự động để phát hiện tệp thiếu, tệp dư hoặc sai lệch nội dung:

```powershell
$src = "E:\Downloads\logmon\feynman\skills\feynman"
$srcFiles = Get-ChildItem -Path $src -Recurse -File
$dstFiles = Get-ChildItem -Path $dst -Recurse -File
$diffs = @()

foreach ($f in $srcFiles) {
  $rel = $f.FullName.Substring($src.Length)
  $target = Join-Path $dst $rel
  if (-not (Test-Path $target)) { $diffs += "MISSING: $rel"; continue }
  if ((Get-FileHash $f.FullName -Algorithm SHA256).Hash -ne (Get-FileHash $target -Algorithm SHA256).Hash) {
    $diffs += "HASH_DIFF: $rel"
  }
}
foreach ($df in $dstFiles) {
  $rel = $df.FullName.Substring($dst.Length)
  if (-not (Test-Path (Join-Path $src $rel))) { $diffs += "EXTRA: $rel" }
}

Write-Output "Source: $($srcFiles.Count) | Target: $($dstFiles.Count) | Diffs: $($diffs.Count)"
$diffs
```

Kết quả hợp lệ phải hiển thị `Source: 29 | Target: 29 | Diffs: 0` trước khi bắt đầu phiên học mới; nếu phát sinh sai lệch hoặc thiếu tệp khi vận hành, các bước kiểm tra bổ sung được thực hiện theo [sổ tay xử lý sự cố](troubleshooting-runbook.md).

Windows PowerShell
Copyright (C) Microsoft Corporation. All rights reserved.

Install the latest PowerShell for new features and improvements! https://aka.ms/PSWindows

PS C:\Windows\System32>
PS C:\Windows\System32> # ============================================
PS C:\Windows\System32> # HAMPer IMAGE PROCESSOR
PS C:\Windows\System32> # OUTPUT: 1122 x 768 PNG TRANSPARENT
PS C:\Windows\System32> # ============================================
PS C:\Windows\System32>
PS C:\Windows\System32> $SourceFolder = "C:\Users\xuan.hoang\Desktop\HÌNH HAMPER Y2027"
PS C:\Windows\System32>
PS C:\Windows\System32> $OutputFolder = Join-Path $SourceFolder "OUTPUT_1122x768_PNG"
PS C:\Windows\System32>
PS C:\Windows\System32> # Kich thuoc anh dau ra
PS C:\Windows\System32> $TargetWidth  = 1122
PS C:\Windows\System32> $TargetHeight = 768
PS C:\Windows\System32>
PS C:\Windows\System32> # Khoang cach san pham den bien canvas
PS C:\Windows\System32> $Margin = 0
PS C:\Windows\System32>
PS C:\Windows\System32> # Nguong nhan dien nen trang (0-255)
PS C:\Windows\System32> # Tang len: xoa nhieu mau trang hon
PS C:\Windows\System32> # Giam xuong: giu lai nhieu chi tiet hon
PS C:\Windows\System32> $Threshold = 242
PS C:\Windows\System32>
PS C:\Windows\System32> # Tao folder output
PS C:\Windows\System32> New-Item -ItemType Directory -Force -Path $OutputFolder | Out-Null
PS C:\Windows\System32>
PS C:\Windows\System32> # Nap thu vien .NET
PS C:\Windows\System32> Add-Type -AssemblyName System.Drawing
PS C:\Windows\System32>
PS C:\Windows\System32> # Tao bo xu ly C#
PS C:\Windows\System32> $Code = @'
>> using System;
>> using System.Drawing;
>> using System.Drawing.Imaging;
>> using System.Drawing.Drawing2D;
>> using System.Runtime.InteropServices;
>>
>> public class HamperProcessor
>> {
>>     static bool IsBackground(byte[] p, int i, int threshold)
>>     {
>>         return p[i + 2] >= threshold &&
>>                p[i + 1] >= threshold &&
>>                p[i]     >= threshold;
>>     }
>>
>>     public static void Process(
>>         string input,
>>         string output,
>>         int targetW,
>>         int targetH,
>>         int margin,
>>         int threshold)
>>     {
>>         using (Image source = Image.FromFile(input))
>>         using (Bitmap bmp = new Bitmap(
>>             source.Width,
>>             source.Height,
>>             PixelFormat.Format32bppArgb))
>>         {
>>             int w = bmp.Width;
>>             int h = bmp.Height;
>>
>>             using (Graphics g = Graphics.FromImage(bmp))
>>             {
>>                 g.Clear(Color.Transparent);
>>                 g.DrawImage(source, 0, 0, w, h);
>>             }
>>
>>             Rectangle rect = new Rectangle(0, 0, w, h);
>>
>>             BitmapData data = bmp.LockBits(
>>                 rect,
>>                 ImageLockMode.ReadWrite,
>>                 PixelFormat.Format32bppArgb);
>>
>>             int stride = data.Stride;
>>             int length = stride * h;
>>
>>             byte[] pixels = new byte[length];
>>
>>             Marshal.Copy(data.Scan0, pixels, 0, length);
>>
>>             // Flood fill tu cac canh anh
>>             // Chi xoa vung mau trang lien thong voi vien anh
>>             int[] queue = new int[w * h];
>>             int head = 0;
>>             int tail = 0;
>>
>>             Action<int> AddPixel = (pos) =>
>>             {
>>                 int x = pos % w;
>>                 int y = pos / w;
>>                 int i = y * stride + x * 4;
>>
>>                 if (pixels[i + 3] == 0)
>>                     return;
>>
>>                 if (IsBackground(pixels, i, threshold))
>>                 {
>>                     pixels[i + 3] = 0;
>>                     queue[tail++] = pos;
>>                 }
>>             };
>>
>>             for (int x = 0; x < w; x++)
>>             {
>>                 AddPixel(x);
>>                 AddPixel((h - 1) * w + x);
>>             }
>>
>>             for (int y = 0; y < h; y++)
>>             {
>>                 AddPixel(y * w);
>>                 AddPixel(y * w + w - 1);
>>             }
>>
>>             while (head < tail)
>>             {
>>                 int pos = queue[head++];
>>                 int x = pos % w;
>>                 int y = pos / w;
>>
>>                 if (x > 0) AddPixel(pos - 1);
>>                 if (x < w - 1) AddPixel(pos + 1);
>>                 if (y > 0) AddPixel(pos - w);
>>                 if (y < h - 1) AddPixel(pos + w);
>>             }
>>
>>             // Tim bounding box san pham
>>             int minX = w;
>>             int minY = h;
>>             int maxX = -1;
>>             int maxY = -1;
>>
>>             for (int y = 0; y < h; y++)
>>             {
>>                 for (int x = 0; x < w; x++)
>>                 {
>>                     int i = y * stride + x * 4;
>>
>>                     if (pixels[i + 3] > 0)
>>                     {
>>                         if (x < minX) minX = x;
>>                         if (x > maxX) maxX = x;
>>                         if (y < minY) minY = y;
>>                         if (y > maxY) maxY = y;
>>                     }
>>                 }
>>             }
>>
>>             if (maxX < minX || maxY < minY)
>>                 throw new Exception("Khong tim thay san pham.");
>>
>>             // Ghi lai anh da tach nen
>>             Marshal.Copy(pixels, 0, data.Scan0, length);
>>             bmp.UnlockBits(data);
>>
>>             // Crop sat bien san pham
>>             int cropW = maxX - minX + 1;
>>             int cropH = maxY - minY + 1;
>>
>>             Rectangle crop = new Rectangle(
>>                 minX, minY, cropW, cropH);
>>
>>             // Tinh ti le resize, khong lam meo san pham
>>             double scale = Math.Min(
>>                 (double)(targetW - 2 * margin) / cropW,
>>                 (double)(targetH - 2 * margin) / cropH
>>             );
>>
>>             int newW = Math.Max(1, (int)Math.Round(cropW * scale));
>>             int newH = Math.Max(1, (int)Math.Round(cropH * scale));
>>
>>             int xPos = (targetW - newW) / 2;
>>             int yPos = (targetH - newH) / 2;
>>
>>             // Tao canvas trong suot
>>             using (Bitmap result = new Bitmap(
>>                 targetW, targetH, PixelFormat.Format32bppArgb))
>>             {
>>                 using (Graphics g = Graphics.FromImage(result))
>>                 {
>>                     g.Clear(Color.Transparent);
>>
>>                     g.CompositingQuality =
>>                         CompositingQuality.HighQuality;
>>
>>                     g.InterpolationMode =
>>                         InterpolationMode.HighQualityBicubic;
>>
>>                     g.SmoothingMode =
>>                         SmoothingMode.HighQuality;
>>
>>                     g.PixelOffsetMode =
>>                         PixelOffsetMode.HighQuality;
>>
>>                     g.DrawImage(
>>                         bmp,
>>                         new Rectangle(xPos, yPos, newW, newH),
>>                         crop,
>>                         GraphicsUnit.Pixel
>>                     );
>>                 }
>>
>>                 result.Save(output, ImageFormat.Png);
>>             }
>>         }
>>     }
>> }
>> '@
PS C:\Windows\System32>
PS C:\Windows\System32> Add-Type -TypeDefinition $Code -ReferencedAssemblies System.Drawing
PS C:\Windows\System32>
PS C:\Windows\System32> # Lay danh sach anh
PS C:\Windows\System32> $Files = Get-ChildItem -LiteralPath $SourceFolder -File |
>>     Where-Object {
>>         $_.Extension -match '^\.(jpg|jpeg|png|bmp|tif|tiff)$'
>>     }
PS C:\Windows\System32>
PS C:\Windows\System32> Write-Host "Tong so anh: $($Files.Count)" -ForegroundColor Cyan
Tong so anh: 87
PS C:\Windows\System32>
PS C:\Windows\System32> $Success = 0
PS C:\Windows\System32> $Failed = 0
PS C:\Windows\System32>
PS C:\Windows\System32> foreach ($File in $Files) {
>>
>>     $OutputFile = Join-Path $OutputFolder (
>>         [IO.Path]::GetFileNameWithoutExtension($File.Name) + ".png"
>>     )
>>
>>     try {
>>
>>         [HamperProcessor]::Process(
>>             $File.FullName,
>>             $OutputFile,
>>             $TargetWidth,
>>             $TargetHeight,
>>             $Margin,
>>             $Threshold
>>         )
>>
>>         $Success++
>>
>>         Write-Host "[OK] $($File.Name)" -ForegroundColor Green
>>
>>     }
>>     catch {
>>
>>         $Failed++
>>
>>         Write-Host "[ERROR] $($File.Name): $($_.Exception.Message)" `
>>             -ForegroundColor Red
>>     }
>> }
[OK] 03138304 (1).png
[OK] 03138304 (2).png
[OK] 09642133.png
[OK] 09642157.png
[OK] 09642164.png
[OK] 09642171.png
[OK] 09642188.png
[OK] 09642232.png
[OK] 09678675.png
[OK] 09678682.png
[OK] 09678699.png
[OK] 09678712.png
[OK] 09678743.png
[OK] 09678750 (1).png
[OK] 09678750 (2).png
[OK] 09678767.png
[OK] 09678774.png
[OK] 09678798.png
[OK] 09678804.png
[OK] 09678811.png
[OK] 09678828.png
[OK] 09678835.png
[OK] 09678859.png
[OK] 09678880 (1).png
[OK] 09678880 (2).png
[OK] 09678897.png
[OK] 10193976.png
[OK] 10193990.png
[OK] 10987452 (1).png
[OK] 10987452 (2).png
[OK] 10987469 (1).png
[OK] 10987469 (2).png
[OK] 10987506 (1).png
[OK] 10987506 (2).png
[OK] 10987520 (1).png
[OK] 10987520 (2).png
[OK] 10987544.png
[OK] 10987551 (1).png
[OK] 10987551 (2).png
[OK] 10987568.png
[OK] 10987575 (1).png
[OK] 10987575 (2).png
[OK] 10987582.png
[OK] 10987599.png
[OK] 11025610 (1).png
[OK] 11025610 (2).png
[OK] 11731962 (1).png
[OK] 11731962 (2).png
[OK] 11731979 (1).png
[OK] 11731979 (2).png
[OK] 11731986 (1).png
[OK] 11731986 (2).png
[OK] 11731993 (1).png
[OK] 11731993 (2).png
[OK] 11732006 (1).png
[OK] 11732006 (2).jpg
[OK] 11732013 (1).png
[OK] 11732013 (2).jpg
[OK] 11732020 (1).png
[OK] 11732020 (2).png
[OK] 11732037 (1).png
[OK] 11732037 (2).png
[OK] 11732044.png
[OK] 11732051 (1).png
[OK] 11732051 (2).png
[OK] 11732068 (1).png
[OK] 11732068 (2).png
[OK] 11732075 (1).png
[OK] 11732075 (2).png
[OK] 11732082 (1).png
[OK] 11732082 (2).png
[OK] 11732099 (1).jpg
[OK] 11732099 (2).png
[OK] 11732105.png
[OK] 11732112 (1).png
[OK] 11732112 (2).png
[OK] 11736769.png
[OK] 11775720 (1).png
[OK] 11775720 (2).png
[OK] 11775737 (1).png
[OK] 11775737 (2).png
[OK] 11775751 (1).png
[OK] 11775751 (2).png
[OK] 11775768.png
[OK] 11775775 (1).png
[OK] 11775775 (2).png
[OK] 11775782.png
PS C:\Windows\System32>
PS C:\Windows\System32> Write-Host ""

PS C:\Windows\System32> Write-Host "========== KET QUA ==========" -ForegroundColor Cyan
========== KET QUA ==========
PS C:\Windows\System32> Write-Host "Thanh cong: $Success" -ForegroundColor Green
Thanh cong: 87
PS C:\Windows\System32> Write-Host "That bai: $Failed" -ForegroundColor Red
That bai: 0
PS C:\Windows\System32> Write-Host "Folder ket qua: $OutputFolder" -ForegroundColor Yellow
Folder ket qua: C:\Users\xuan.hoang\Desktop\HÌNH HAMPER Y2027\OUTPUT_1122x768_PNG
PS C:\Windows\System32>

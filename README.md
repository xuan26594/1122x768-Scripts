# ============================================
# HAMPer IMAGE PROCESSOR
# OUTPUT: 1122 x 768 PNG TRANSPARENT
# ============================================

$SourceFolder = "C:\Users\xuan.hoang\Desktop\HÌNH HAMPER Y2027"

$OutputFolder = Join-Path $SourceFolder "OUTPUT_1122x768_PNG"

# Kich thuoc anh dau ra
$TargetWidth  = 1122
$TargetHeight = 768

# Khoang cach san pham den bien canvas
$Margin = 35

# Nguong nhan dien nen trang (0-255)
# Tang len: xoa nhieu mau trang hon
# Giam xuong: giu lai nhieu chi tiet hon
$Threshold = 242

# Tao folder output
New-Item -ItemType Directory -Force -Path $OutputFolder | Out-Null

# Nap thu vien .NET
Add-Type -AssemblyName System.Drawing

# Tao bo xu ly C#
$Code = @'
using System;
using System.Drawing;
using System.Drawing.Imaging;
using System.Drawing.Drawing2D;
using System.Runtime.InteropServices;

public class HamperProcessor
{
    static bool IsBackground(byte[] p, int i, int threshold)
    {
        return p[i + 2] >= threshold &&
               p[i + 1] >= threshold &&
               p[i]     >= threshold;
    }

    public static void Process(
        string input,
        string output,
        int targetW,
        int targetH,
        int margin,
        int threshold)
    {
        using (Image source = Image.FromFile(input))
        using (Bitmap bmp = new Bitmap(
            source.Width,
            source.Height,
            PixelFormat.Format32bppArgb))
        {
            int w = bmp.Width;
            int h = bmp.Height;

            using (Graphics g = Graphics.FromImage(bmp))
            {
                g.Clear(Color.Transparent);
                g.DrawImage(source, 0, 0, w, h);
            }

            Rectangle rect = new Rectangle(0, 0, w, h);

            BitmapData data = bmp.LockBits(
                rect,
                ImageLockMode.ReadWrite,
                PixelFormat.Format32bppArgb);

            int stride = data.Stride;
            int length = stride * h;

            byte[] pixels = new byte[length];

            Marshal.Copy(data.Scan0, pixels, 0, length);

            // Flood fill tu cac canh anh
            // Chi xoa vung mau trang lien thong voi vien anh
            int[] queue = new int[w * h];
            int head = 0;
            int tail = 0;

            Action<int> AddPixel = (pos) =>
            {
                int x = pos % w;
                int y = pos / w;
                int i = y * stride + x * 4;

                if (pixels[i + 3] == 0)
                    return;

                if (IsBackground(pixels, i, threshold))
                {
                    pixels[i + 3] = 0;
                    queue[tail++] = pos;
                }
            };

            for (int x = 0; x < w; x++)
            {
                AddPixel(x);
                AddPixel((h - 1) * w + x);
            }

            for (int y = 0; y < h; y++)
            {
                AddPixel(y * w);
                AddPixel(y * w + w - 1);
            }

            while (head < tail)
            {
                int pos = queue[head++];
                int x = pos % w;
                int y = pos / w;

                if (x > 0) AddPixel(pos - 1);
                if (x < w - 1) AddPixel(pos + 1);
                if (y > 0) AddPixel(pos - w);
                if (y < h - 1) AddPixel(pos + w);
            }

            // Tim bounding box san pham
            int minX = w;
            int minY = h;
            int maxX = -1;
            int maxY = -1;

            for (int y = 0; y < h; y++)
            {
                for (int x = 0; x < w; x++)
                {
                    int i = y * stride + x * 4;

                    if (pixels[i + 3] > 0)
                    {
                        if (x < minX) minX = x;
                        if (x > maxX) maxX = x;
                        if (y < minY) minY = y;
                        if (y > maxY) maxY = y;
                    }
                }
            }

            if (maxX < minX || maxY < minY)
                throw new Exception("Khong tim thay san pham.");

            // Ghi lai anh da tach nen
            Marshal.Copy(pixels, 0, data.Scan0, length);
            bmp.UnlockBits(data);

            // Crop sat bien san pham
            int cropW = maxX - minX + 1;
            int cropH = maxY - minY + 1;

            Rectangle crop = new Rectangle(
                minX, minY, cropW, cropH);

            // Tinh ti le resize, khong lam meo san pham
            double scale = Math.Min(
                (double)(targetW - 2 * margin) / cropW,
                (double)(targetH - 2 * margin) / cropH
            );

            int newW = Math.Max(1, (int)Math.Round(cropW * scale));
            int newH = Math.Max(1, (int)Math.Round(cropH * scale));

            int xPos = (targetW - newW) / 2;
            int yPos = (targetH - newH) / 2;

            // Tao canvas trong suot
            using (Bitmap result = new Bitmap(
                targetW, targetH, PixelFormat.Format32bppArgb))
            {
                using (Graphics g = Graphics.FromImage(result))
                {
                    g.Clear(Color.Transparent);

                    g.CompositingQuality =
                        CompositingQuality.HighQuality;

                    g.InterpolationMode =
                        InterpolationMode.HighQualityBicubic;

                    g.SmoothingMode =
                        SmoothingMode.HighQuality;

                    g.PixelOffsetMode =
                        PixelOffsetMode.HighQuality;

                    g.DrawImage(
                        bmp,
                        new Rectangle(xPos, yPos, newW, newH),
                        crop,
                        GraphicsUnit.Pixel
                    );
                }

                result.Save(output, ImageFormat.Png);
            }
        }
    }
}
'@

Add-Type -TypeDefinition $Code -ReferencedAssemblies System.Drawing

# Lay danh sach anh
$Files = Get-ChildItem -LiteralPath $SourceFolder -File |
    Where-Object {
        $_.Extension -match '^\.(jpg|jpeg|png|bmp|tif|tiff)$'
    }

Write-Host "Tong so anh: $($Files.Count)" -ForegroundColor Cyan

$Success = 0
$Failed = 0

foreach ($File in $Files) {

    $OutputFile = Join-Path $OutputFolder (
        [IO.Path]::GetFileNameWithoutExtension($File.Name) + ".png"
    )

    try {

        [HamperProcessor]::Process(
            $File.FullName,
            $OutputFile,
            $TargetWidth,
            $TargetHeight,
            $Margin,
            $Threshold
        )

        $Success++

        Write-Host "[OK] $($File.Name)" -ForegroundColor Green

    }
    catch {

        $Failed++

        Write-Host "[ERROR] $($File.Name): $($_.Exception.Message)" `
            -ForegroundColor Red
    }
}

Write-Host ""
Write-Host "========== KET QUA ==========" -ForegroundColor Cyan
Write-Host "Thanh cong: $Success" -ForegroundColor Green
Write-Host "That bai: $Failed" -ForegroundColor Red
Write-Host "Folder ket qua: $OutputFolder" -ForegroundColor Yellow

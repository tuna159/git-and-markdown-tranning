# Kich Ban Demo Git Va Markdown

File nay goi y mot kich ban ngan de demo trong lop hoac buoi thuyet trinh.

## 1. Gioi thieu nhanh

Noi trong 30 giay:

- Git la cong cu quan ly phien ban.
- GitHub la noi luu repo online va ho tro lam viec nhom.
- Markdown la cu phap viet tai lieu pho bien tren GitHub.

## 2. Demo Git status

Chay:

```bash
git status
```

Giai thich:

- File mau do: file chua duoc Git theo doi hoac da bi sua.
- File mau xanh: file da duoc dua vao staging.
- "nothing to commit": moi thu da sach.

## 3. Sua mot file Markdown

Mo `examples/markdown-demo.md`, sua mot dong bat ky, sau do chay:

```bash
git diff
git status
```

Giai thich:

- `git diff` cho biet noi dung thay doi.
- `git status` cho biet trang thai file.

## 4. Add va commit

```bash
git add examples/markdown-demo.md
git commit -m "update markdown demo"
```

Giai thich:

- `git add` la buoc chon thay doi muon luu.
- `git commit` tao moc lich su moi.

## 5. Xem lich su

```bash
git log --oneline
```

Giai thich:

- Moi dong la mot commit.
- Ma dau dong la commit hash ngan.

## 6. Push len GitHub

```bash
git push
```

Giai thich:

- Push dua commit tu may len GitHub.
- Neu bi loi quyen, can dang nhap dung tai khoan GitHub.

## 7. Ket thuc

Tom tat:

- Git theo doi thay doi.
- Commit luu lai mot phien ban.
- GitHub giup chia se repo online.
- Markdown giup viet tai lieu ro rang, de doc.


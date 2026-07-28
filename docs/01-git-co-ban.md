# Git Co Ban

Git la cong cu quan ly phien ban. No giup minh theo doi lich su thay doi cua code/tai lieu, quay lai phien ban cu, va lam viec nhom de dang hon.

## 1. Repository

Repository, hay repo, la thu muc du an duoc Git theo doi.
123
```bash
git init
```

Lenh tren bien thu muc hien tai thanh mot Git repository.
hom nay la thu 3

## 2. Working Directory, Staging Area, Repository

| Khu vuc | Y nghia |
| --- | --- |
| Working Directory | Noi minh dang sua file |
| Staging Area | Noi chuan bi file truoc khi commit |
| Repository | Noi luu lich su commit |

Workflow co ban:

```bash
git status
git add README.md
git commit -m "update readme"
```

## 3. Cac lenh hay dung

### Kiem tra trang thai

```bash
git status
```

Dung de xem file nao moi, file nao da sua, file nao da dua vao staging.

### Dua file vao staging

```bash
git add ten-file.md
git add .
```

`git add .` dua tat ca thay doi hien tai vao staging.

### Tao commit

```bash
git commit -m "noi dung commit"
```

Commit nen ngan gon, ro y, noi dung bat dau bang dong tu.

Vi du:

- `add markdown demo files`
- `fix typo in git guide`
- `update practice exercise`

### Xem lich su commit

```bash
git log --oneline
```

Lenh nay hien thi lich su commit gon hon.

### Ket noi GitHub

```bash
git remote add origin https://github.com/user/repo.git
git push -u origin main
```

`origin` la ten thuong dung cho remote tren GitHub.

## 4. Branch

Branch giup tao nhanh mot nhanh lam viec rieng.

```bash
git branch feature-demo
git switch feature-demo
```

Sau khi xong co the merge ve `main`.

```bash
git switch main
git merge feature-demo
```

## 5. Thong diep commit tot

Mot commit message tot nen tra loi cau hoi: "Commit nay lam gi?"

Nen:

```text
add markdown cheat sheet
```

Khong nen:

```text
sua sua
```


# Huong dan Git va commit ND-Lab01

## Trang thai hien tai

Neu lenh Git vua chay thanh cong, repository da duoc khoi tao, co commit `first commit`, nhanh `master` va remote `origin` tro den:

```text
https://github.com/nmquys/HD-Lab01.git
```

Vi vay khong chay lai `git init` hoac `git remote add origin`. Kiem tra truoc khi lam tiep:

```bash
git status
git remote -v
git log --oneline --decorate -5
```

Neu thay thay doi da stage tu truoc, kiem tra `git diff --cached` de biet chung se vao commit nao. Khong commit cac file tam hoac moi truong ao nhu `.venv/` va `.README-preview.html`. Khong them `GIT_COMMIT_GUIDE.md` vao commit; day la file huong dan rieng de ban tu lam.

## Commit 1: Ke hoach va topology

Them README, bao cao Markdown va anh topology neu day la cac tai lieu da chot:

```bash
git add -- README.md topology.png
git diff --cached --stat
git diff --cached
git commit -m "plan: topology, addressing table, predict"
```

Neu mot file chua san sang, bo ten file do khoi lenh `git add`. Khong them cac PDF huong dan goc vao repository neu giang vien khong yeu cau.

## Commit 2: Cau hinh

Them cac file cau hinh router:

```bash
git add -- R1-ISP.txt R2-Central.txt
git diff --cached --stat
git diff --cached
git commit -m "configure: interfaces, clock rate, static routes"
```

Neu tao them file cau hinh switch theo yeu cau, them file do vao lenh `git add` sau khi kiem tra noi dung.

## Commit 3: Bao cao PDF

File PDF report hien co la `22110179_NguyenMinhQuy_HD-Lab01.pdf`. Bao cao van con cac muc ket qua va evidence Packet Tracer chua thuc hien; chi commit PDF nay neu ban chap nhan trang thai do. Khong them `.pkt` hoac thu muc `evidence/` neu chua tao va kiem tra chung.

```bash
git add -- 22110179_NguyenMinhQuy_HD-Lab01.pdf
git diff --cached --stat
git diff --cached
git commit -m "report: add student PDF report"
```

## Day commit len GitHub

Sau khi da tao cac commit:

```bash
git status
git push -u origin master
```

Neu nhanh hien tai khong phai `master`, xem ten nhanh bang `git branch --show-current` va push nhanh do thay cho `master`. Dam bao `git status` bao working tree clean sau khi push.

## Kiem tra nhanh

```bash
git log --oneline --decorate -5
git remote -v
git status --short
```

Thu tu commit mong muon:

1. `plan: topology, addressing table, predict`
2. `configure: interfaces, clock rate, static routes`
3. `report: add student PDF report`
# Android Studio Theory

Institute of Space Technology, Department of Computer Science: Semester 5A.

Two LaTeX assignments on Android app release and Google Play publishing.

| Folder | Contents |
|---|---|
| `login-assignment/` | University Admission login app: versioning, keystore signing, signed AAB, source code and screenshots |
| `versioning-report/` | Theory report on versionCode/versionName, keystores, APK vs AAB and Play Console publishing |

Each folder has `report.tex`, an `images/` folder and the compiled PDF.

## Build

**Overleaf:** create a new project, upload the folder's `report.tex` and `images/`, then click Recompile.

**Locally:**
```bash
cd login-assignment   # or versioning-report
pdflatex report.tex && pdflatex report.tex
```
Run it twice so the table of contents is filled in.

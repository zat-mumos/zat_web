# ZAT Website

# 1. Clone
```
git clone git@git.inf.h-brs.de:zat-rhein-ruhr/zat-prototype-demo/zat_web.git
cd zat_web/
```

# 2. Install Hugo (if not already installed)
# macOS
```
brew install hugo
```

# Windows (using Chocolatey)
```
choco install hugo-extended
```
# Linux
```
sudo snap install hugo
```

# 4. Serve locally
```
hugo server
```

Make sure:
1. You need Hugo extended version (the book theme requires it — regular Hugo won't work)
2. Run hugo server from the root of the repo, not inside the theme folder

**So a good sanity check command to tell them to run first:
bash**
```
hugo version
```
should say "hugo extended" somewhere in the output
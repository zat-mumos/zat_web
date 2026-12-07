# ZAT Website

# 1. Clone the repository.
```
git clone git@git.inf.h-brs.de:zat-rhein-ruhr/zat-prototype-demo/zat_web.git
cd zat_web/
```

# 2. Install Hugo (if not already installed).
# macOS
```
brew install hugo
```

# Windows (using Chocolatey)
```
choco install hugo-extended
```
# Ubuntu Linux
```
sudo snap install hugo
```

# 3. Serve the site locally.
```
hugo server
```

Run hugo server from the root of the repo, not inside the theme folder.

Make sure you have Hugo extended version since the book theme requires it.

```
hugo version
```
Running the above command should print "hugo extended" somewhere in the output.

The 'hugo-book' theme in the 'themes' directory by Alex Shpak is under the MIT License.

The files under the 'assets' and 'content' directories are under
Creative Commons Attribution-ShareAlike 4.0 International.

Any other files are under the GNU General Public License version 3 or later.

See the 'LICENSES' directory for the conditions of these licenses.

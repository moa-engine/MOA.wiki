If you are currently using previous releases of MOA, you can upgrade to the latest release using Git.

### 1. Save your local changes
```bash
git stash
```

### 2. Fetch the latest changes from the MOA repository
```bash
git pull origin main
```

### 3. Fetch the repository tags
```bash
git fetch --tags
```

Now, go to the MOA [releases page](https://github.com/moa-engine/MOA/releases), take the tag of the latest version, and replace `<latest_release_tag>` in the following command:

```bash
git checkout tags/<latest_release_tag>
```

### 4. Now restore your local changes
```bash
git stash pop
```

### 5. Then, to update dependencies:
```bash
pip install --upgrade -r requirements.txt
``` 
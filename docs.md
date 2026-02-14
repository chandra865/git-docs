# Setting up multiple Git accounts (work + personal) on the same machine is very common — especially if you're pushing to both personal GitHub and company repositories.

Here’s the standard, clean way to do it using SSH keys.

## Step 1: Generate Separate SSH Keys

You need two different SSH key pairs: one for your personal account and one for your work account.

### Generate Personal Key:

```bash
ssh-keygen -t ed25519 -C "[EMAIL_ADDRESS]" -f ~/.ssh/id_ed25519_personal
```

### Generate Work Key:

```bash
ssh-keygen -t ed25519 -C "[EMAIL_ADDRESS]" -f ~/.ssh/id_ed25519_work
```

When asked for a passphrase, you can enter one (recommended for security) or leave it empty.

## Step 2: Add Keys to SSH Agent

Start the SSH agent:

```bash
eval "$(ssh-agent -s)"
```

Add both keys to the agent:

```bash
ssh-add ~/.ssh/id_ed25519_personal
ssh-add ~/.ssh/id_ed25519_work
```

## Step 3: Configure SSH Config File

Create or edit `~/.ssh/config` and add the following:

```
Host github.com-personal
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_personal
  IdentitiesOnly yes

Host github.com-work
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_work
  IdentitiesOnly yes
```

This tells SSH: "When I connect to 'github.com-personal', use the personal key; when I connect to 'github.com-work', use the work key."

## Step 4: Add SSH Keys to GitHub

Copy the public key content for each:

```bash
cat ~/.ssh/id_ed25519_personal.pub
cat ~/.ssh/id_ed25519_work.pub
```

Go to your GitHub account settings → SSH and GPG keys:

- Add the personal key to your personal GitHub account.
- Add the work key to your work GitHub account.

## Step 5: Clone Repositories Using the Correct Host Alias

When cloning, use the host alias from your SSH config:

### Personal repo:

```bash
git clone git@github.com-personal:your-personal-username/repo.git
```

### Work repo:

```bash
git clone git@github.com-work:your-work-username/repo.git
```

## Step 6: Configure Git User Identity per Repository

For each repository, set the correct user identity:

### For personal repos:

```bash
git config user.name "Your Personal Name"
git config user.email "[EMAIL_ADDRESS]"
```

### For work repos:

```bash
git config user.name "Your Work Name"
git config user.email "[EMAIL_ADDRESS]"
```

## Alternative: Use a Global Config with Conditional Includes

If you want to avoid setting this per repo, you can use a global config that automatically selects the right identity based on the repo path:



```
[includeIf "gitdir:[PATH_TO_WORK_FOLDER_PATH]/"]
  path = ~/.gitconfig-work

[includeIf "gitdir:[PATH_TO_PERSONAL_FOLDER_PATH]/"]
  path = ~/.gitconfig-personal
```


Create a file `~/.gitconfig-work`:

```
[user]
  name = Your Work Name
  email = [EMAIL_ADDRESS]
```

Create a file `~/.gitconfig-personal`:

```
[user]
  name = Your Personal Name
  email = [EMAIL_ADDRESS]
```





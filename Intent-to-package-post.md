## Maintenance
* [x] [Link to ITP post](https://github.com/pre-commit/pre-commit/issues/1006)

## Intent to package: Snaps are universal Linux packages
Dear maintainer(s), 

[Snaps are universal Linux packages](https://snapcraft.io) that can be installed and run on many GNU+Linux distributions with ease.  I've been following the [Snapcrafters](https://forum.snapcraft.io/t/join-snapcrafters/1325) instructions and [have built a working snapcraft recipe](https://github.com/Lin-Buo-Ren/pre-commit-snap/blob/master/snap/snapcraft.yaml), you may try it by running the following commands after [installing snapd](https://docs.snapcraft.io/installing-snapd/6735):

    sudo snap install --classic snapcraft
    sudo snap install --beta --classic multipass
    git clone --depth=1 https://github.com/Lin-Buo-Ren/pre-commit-snap.git
    cd pre-commit
    snapcraft
    sudo snap install --classic pre-commit_*.snap

I'm also looking forward to working with you to make the packaging work upstream (if you're interested).  You may want to check out the [documentation](https://docs.snapcraft.io), registering a developer account on the [Snap Store](https://snapcraft.io/store), and [get in touch with us](https://forum.snapcraft.io) to transfer the work under your control.

Thanks for your time and attention.
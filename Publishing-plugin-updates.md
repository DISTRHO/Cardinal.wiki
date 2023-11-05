1. fork [Cardinal](https://github.com/DISTRHO/Cardinal.git) on github

2. clone your fork 

```
git clone --depth 1 --recursive --shallow-submodules git@github.com:YOUR_GITHUB_ACCOUNT/Cardinal.git
```

> `--depth 1` and `--shallow-submodules` saves download bandwidth and time

<details>
<summary> use an existing clone (see details) </summary>

* set the origin to your fork inside the root of the Cardinal directory

```
git remote remove origin
git remote add origin git@github.com:YOUR_FORKED_ACCOUNT/Cardinal.git
```

* make sure all cardinal code and submodules are updated, to reduce risks of merge conflicts

```
git pull
git submodule update --init --recursive
```
</details>

3. create a new branch **at the root of the Cardinal directory** for preparing the plugin update

`Cardinal/`
```
git checkout -b update-YOUR_PLUGIN
```

4. go into your plugin folder and update it

```
cd plugins/YOUR_PLUGIN
git checkout YOUR_PLUGINS_MAIN_BRANCH
git pull
```

> Note that the active commit on that plugin folder is going to be the one used by cardinal at the end.

5. ping us **if any new modules were introduced**, so we can add them and check for function/symbol name conflicts with other modules (this last step is automated).
> It shouldn't be on single module devs to ensure global compat with other modules, as official Rack does not care, it is Cardinal's job here to ensure they all work together nicely

6. commit and push your changes from the root of the Cardinal directory

`Cardinal/`
```
git commit -am "updating YOUR_PLUGIN"
git push -u origin update-YOUR_PLUGIN
```

7. open a pull request against the official Cardinal github project
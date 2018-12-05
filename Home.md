Welcome to the nionui-launcher wiki!

# Instructions for release

- Make changes to nionui-launcher and test on all platforms.
- Update version in Info.plist. Tag nionui-launcher.
- Push changes, including tags.
- Update versions in nionui-tool. CHANGES, setup.py, meta.yaml, pypi_setup.py, and build_conda.py. Push.
- On each platform, run build_conda.py. Upload. user nion
- On macOS, prepare pypi wheels using pypi_setup.py. Upload.
- Merge nionswift-launcher. Update versions in Info.plist. Tag. Push version, tags.
- Update versions in nionswift-tool. CHANGES, setup.py, meta.yaml, pypi_setup.py, and build_conda.py. Push.
- On each platform, run build_conda.py. Upload. user nion
- On macOS, prepare pypi wheels using pypi_setup.py. Upload.

#### Here's some information about **links** in the Documentation

For **shared** content (eg. `cli` or `webhooks`): 

- `../cli`
- `../webhooks/#introduction`

For **core** specific content, the prefix goes `/core/........` 

- `/core/tinker/....`
- `/core/mode/....`
- `/core/connect/#connecting-your-device-listening-mode`

For **photon** specific content, the prefix goes `/photon/........` 

- `/photon/tinker/....`
- `/photon/mode/....`
- `/photon/connect/#connecting-your-device-listening-mode`

Please do not use things like:

- `http://docs/particle.io/photon/mode/....`  <--- hard-coding link is a no-no
- `http://docs/particle.io/core/mode/....`    <--- hard-coding link is a no-no
- `http://docs/particle.io/connect/....`      <--- hard-coding link + none device specific is even more no-no
- `/photon/mode` in **core** or **shared** content
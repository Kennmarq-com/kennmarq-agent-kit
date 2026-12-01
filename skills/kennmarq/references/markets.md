# Markets: what each call must send

`markets` names the countries the app serves. Each file is then marked for their laws and gets a receipt
(`GET /v1/marks/{id}/receipt`). A call missing what a market needs is refused before anything is counted, with a
message naming the missing field, so a mistake shows up while you build.

| Market | Law | The call must send | Visible label |
| --- | --- | --- | --- |
| `eu` | EU AI Act, Article 50 | nothing more; `provider` and `app_name` are recommended | on deep fakes (`deepfake: true`) |
| an EU member state (`de`, `it`…) | the AI Act, plus that state's own rules | what its own rules add | on deep fakes, or where its rules need one |
| `us-ca` | California AI Transparency Act | `provider`, `app_name`, `app_version` | no |
| `us-wa` | Washington HB 1170 (from 1 February 2027) | `provider`, `app_name`, `app_version` | no |
| `us-ut` | Utah HB 276 (from 1 January 2027) | nothing more | no |
| `us` | the three states above (it doesn't cover the other states' rules yet, Connecticut's PA 26-15 among them) | `provider`, `app_name`, `app_version` | no |
| `kr` | South Korea, AI Basic Act | nothing more | on deep fakes (a song: the spoken notice, in Korean) |
| `in` | India, IT Rules amendment of 2026 | `app_name` | on every image and video; a song gets the spoken notice, in English (or Hindi) |
| `cn` | China, Labelling Measures and GB 45438-2025 | `provider` (or also `provider_code`, TC260's code): China's implicit label names it | on every image and video, in Chinese at `x-large` (a clip runs 2 s or more; not with a `kr` deep fake, whose label is Korean or English: mark once per market); a song gets the spoken notice in Chinese |
| any other ISO code (`jp`, `gb`, `br`…) | that country's rules, from the world law map | what its rules need | where its rules need one |

A song has no pictures for the visible label: where a market's rules need a notice people can hear, the API speaks one
before its sound instead (`spoken_notice`, on by itself there and for a deep fake; `notice_language` picks its language).
One notice serves every market of the call, in a language they all take (the EU: English, or the song's own language
named in `notice_language`); markets with none in common, such as `cn` with `in`, are refused: mark once per market.

A 3D model as GLB or glTF takes the visible label in the file: a node in each scene showing the pill at a corner,
front and back, sized from the scene so viewers that fit it in view show it, AR included. For `cn` it's on by itself,
"AI生成" at x-large, as China's rules want in a model people can download. A PLY or OBJ can't hold one: send GLB or
glTF for `cn`, or hand the file over only at the user's request, as China's Art. 9 allows. Where your app frames the
scene itself, wrap the viewer in `<kennmarq-label mode="overlay" label-lang="zh">`, from https://kennmarq.com/label.js, and send
`scene_label=true`: the receipt then says your app shows it. Keep the `.c2pa` sidecar the answer returns next to
the model (its address is in the model's metadata).

Refused: `global` (name the markets instead, e.g. `eu,us,kr,in,jp`).

When unsure which markets an app serves, ask the user. Each country's rules, with links to the government texts:
https://kennmarq.com/docs/laws

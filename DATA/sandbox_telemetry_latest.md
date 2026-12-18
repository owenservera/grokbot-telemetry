# sandbox_telemetry_parse — 2026-12-18 15:05:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5895715 lines=12790
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5750 |
| `process_role_sample` | 5750 |
| `store_fuse_start` | 1280 |
| `egress_tunnel` | 5 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 5750} |
| `chromeGpuPssKb` | {'int': 5750} |
| `chromeOtherPssKb` | {'int': 5750} |
| `chromeProcesses` | {'int': 5750} |
| `chromeProfiles` | {'int': 5750} |
| `chromeRendererMaxPssKb` | {'int': 5750} |
| `chromeRendererPssKb` | {'int': 5750} |
| `chromeRenderers` | {'int': 5750} |
| `chromeTabs` | {'int': 5750} |
| `chromeTabsProbedProfiles` | {'int': 5750} |
| `chromeUtilityPssKb` | {'int': 5750} |
| `desktopPssKb` | {'int': 5750} |
| `hostPssKb` | {'int': 5750} |
| `kind` | {'str': 5750} |
| `memAvailableKb` | {'int': 5750} |
| `memTotalKb` | {'int': 5750} |
| `otherPssKb` | {'int': 5750} |
| `processes` | {'int': 5750} |
| `pssFallbackProcesses` | {'int': 5750} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5750} |
| `boundedLogPssKb` | {'int': 5750} |
| `boxNodeOtherPssKb` | {'int': 5750} |
| `cookiePersistPssKb` | {'int': 5750} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5750} |
| `execDaemonWindowProcesses` | {'int': 5750} |
| `execDaemonWindowPssKb` | {'int': 5750} |
| `kind` | {'str': 5750} |
| `playwrightServerPssKb` | {'int': 5750} |
| `playwrightWorkerPssKb` | {'int': 5750} |
| `sandHostPssKb` | {'int': 5750} |
| `sessionSyncPssKb` | {'int': 5750} |
| `supervisorPssKb` | {'int': 5750} |
| `uaGovernorPssKb` | {'int': 5750} |
| `unrecognizedNodeProcesses` | {'int': 5750} |
| `unrecognizedNodePssKb` | {'int': 5750} |
| `webBotAuthPssKb` | {'int': 5750} |
| `windowRouterPssKb` | {'int': 5750} |
| `xfcePanelPssKb` | {'int': 5750} |
| `xvfbPssKb` | {'int': 5750} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1280} |
| `kind` | {'str': 1280} |
| `source` | {'str': 1280} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5750 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

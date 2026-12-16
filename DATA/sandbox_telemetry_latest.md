# sandbox_telemetry_parse — 2026-12-16 02:00:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3176287 lines=6954
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3097 |
| `process_role_sample` | 3097 |
| `store_fuse_start` | 750 |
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
| `chromeBrowserPssKb` | {'int': 3097} |
| `chromeGpuPssKb` | {'int': 3097} |
| `chromeOtherPssKb` | {'int': 3097} |
| `chromeProcesses` | {'int': 3097} |
| `chromeProfiles` | {'int': 3097} |
| `chromeRendererMaxPssKb` | {'int': 3097} |
| `chromeRendererPssKb` | {'int': 3097} |
| `chromeRenderers` | {'int': 3097} |
| `chromeTabs` | {'int': 3097} |
| `chromeTabsProbedProfiles` | {'int': 3097} |
| `chromeUtilityPssKb` | {'int': 3097} |
| `desktopPssKb` | {'int': 3097} |
| `hostPssKb` | {'int': 3097} |
| `kind` | {'str': 3097} |
| `memAvailableKb` | {'int': 3097} |
| `memTotalKb` | {'int': 3097} |
| `otherPssKb` | {'int': 3097} |
| `processes` | {'int': 3097} |
| `pssFallbackProcesses` | {'int': 3097} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3097} |
| `boundedLogPssKb` | {'int': 3097} |
| `boxNodeOtherPssKb` | {'int': 3097} |
| `cookiePersistPssKb` | {'int': 3097} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3097} |
| `execDaemonWindowProcesses` | {'int': 3097} |
| `execDaemonWindowPssKb` | {'int': 3097} |
| `kind` | {'str': 3097} |
| `playwrightServerPssKb` | {'int': 3097} |
| `playwrightWorkerPssKb` | {'int': 3097} |
| `sandHostPssKb` | {'int': 3097} |
| `sessionSyncPssKb` | {'int': 3097} |
| `supervisorPssKb` | {'int': 3097} |
| `uaGovernorPssKb` | {'int': 3097} |
| `unrecognizedNodeProcesses` | {'int': 3097} |
| `unrecognizedNodePssKb` | {'int': 3097} |
| `webBotAuthPssKb` | {'int': 3097} |
| `windowRouterPssKb` | {'int': 3097} |
| `xfcePanelPssKb` | {'int': 3097} |
| `xvfbPssKb` | {'int': 3097} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 750} |
| `kind` | {'str': 750} |
| `source` | {'str': 750} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3097 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

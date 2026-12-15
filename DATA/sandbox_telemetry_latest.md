# sandbox_telemetry_parse — 2026-12-15 06:31:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2333153 lines=5123
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2277 |
| `process_role_sample` | 2277 |
| `store_fuse_start` | 561 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2277} |
| `chromeGpuPssKb` | {'int': 2277} |
| `chromeOtherPssKb` | {'int': 2277} |
| `chromeProcesses` | {'int': 2277} |
| `chromeProfiles` | {'int': 2277} |
| `chromeRendererMaxPssKb` | {'int': 2277} |
| `chromeRendererPssKb` | {'int': 2277} |
| `chromeRenderers` | {'int': 2277} |
| `chromeTabs` | {'int': 2277} |
| `chromeTabsProbedProfiles` | {'int': 2277} |
| `chromeUtilityPssKb` | {'int': 2277} |
| `desktopPssKb` | {'int': 2277} |
| `hostPssKb` | {'int': 2277} |
| `kind` | {'str': 2277} |
| `memAvailableKb` | {'int': 2277} |
| `memTotalKb` | {'int': 2277} |
| `otherPssKb` | {'int': 2277} |
| `processes` | {'int': 2277} |
| `pssFallbackProcesses` | {'int': 2277} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2277} |
| `boundedLogPssKb` | {'int': 2277} |
| `boxNodeOtherPssKb` | {'int': 2277} |
| `cookiePersistPssKb` | {'int': 2277} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2277} |
| `execDaemonWindowProcesses` | {'int': 2277} |
| `execDaemonWindowPssKb` | {'int': 2277} |
| `kind` | {'str': 2277} |
| `playwrightServerPssKb` | {'int': 2277} |
| `playwrightWorkerPssKb` | {'int': 2277} |
| `sandHostPssKb` | {'int': 2277} |
| `sessionSyncPssKb` | {'int': 2277} |
| `supervisorPssKb` | {'int': 2277} |
| `uaGovernorPssKb` | {'int': 2277} |
| `unrecognizedNodeProcesses` | {'int': 2277} |
| `unrecognizedNodePssKb` | {'int': 2277} |
| `webBotAuthPssKb` | {'int': 2277} |
| `windowRouterPssKb` | {'int': 2277} |
| `xfcePanelPssKb` | {'int': 2277} |
| `xvfbPssKb` | {'int': 2277} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 561} |
| `kind` | {'str': 561} |
| `source` | {'str': 561} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2277 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-23 05:42:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8258928 lines=17914
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8056 |
| `process_role_sample` | 8056 |
| `store_fuse_start` | 1790 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 8056} |
| `chromeGpuPssKb` | {'int': 8056} |
| `chromeOtherPssKb` | {'int': 8056} |
| `chromeProcesses` | {'int': 8056} |
| `chromeProfiles` | {'int': 8056} |
| `chromeRendererMaxPssKb` | {'int': 8056} |
| `chromeRendererPssKb` | {'int': 8056} |
| `chromeRenderers` | {'int': 8056} |
| `chromeTabs` | {'int': 8056} |
| `chromeTabsProbedProfiles` | {'int': 8056} |
| `chromeUtilityPssKb` | {'int': 8056} |
| `desktopPssKb` | {'int': 8056} |
| `hostPssKb` | {'int': 8056} |
| `kind` | {'str': 8056} |
| `memAvailableKb` | {'int': 8056} |
| `memTotalKb` | {'int': 8056} |
| `otherPssKb` | {'int': 8056} |
| `processes` | {'int': 8056} |
| `pssFallbackProcesses` | {'int': 8056} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8056} |
| `boundedLogPssKb` | {'int': 8056} |
| `boxNodeOtherPssKb` | {'int': 8056} |
| `cookiePersistPssKb` | {'int': 8056} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8056} |
| `execDaemonWindowProcesses` | {'int': 8056} |
| `execDaemonWindowPssKb` | {'int': 8056} |
| `kind` | {'str': 8056} |
| `playwrightServerPssKb` | {'int': 8056} |
| `playwrightWorkerPssKb` | {'int': 8056} |
| `sandHostPssKb` | {'int': 8056} |
| `sessionSyncPssKb` | {'int': 8056} |
| `supervisorPssKb` | {'int': 8056} |
| `uaGovernorPssKb` | {'int': 8056} |
| `unrecognizedNodeProcesses` | {'int': 8056} |
| `unrecognizedNodePssKb` | {'int': 8056} |
| `webBotAuthPssKb` | {'int': 8056} |
| `windowRouterPssKb` | {'int': 8056} |
| `xfcePanelPssKb` | {'int': 8056} |
| `xvfbPssKb` | {'int': 8056} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1790} |
| `kind` | {'str': 1790} |
| `source` | {'str': 1790} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8056 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

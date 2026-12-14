# sandbox_telemetry_parse — 2026-12-14 20:37:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1906363 lines=4204
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1861 |
| `process_role_sample` | 1861 |
| `store_fuse_start` | 474 |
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
| `chromeBrowserPssKb` | {'int': 1861} |
| `chromeGpuPssKb` | {'int': 1861} |
| `chromeOtherPssKb` | {'int': 1861} |
| `chromeProcesses` | {'int': 1861} |
| `chromeProfiles` | {'int': 1861} |
| `chromeRendererMaxPssKb` | {'int': 1861} |
| `chromeRendererPssKb` | {'int': 1861} |
| `chromeRenderers` | {'int': 1861} |
| `chromeTabs` | {'int': 1861} |
| `chromeTabsProbedProfiles` | {'int': 1861} |
| `chromeUtilityPssKb` | {'int': 1861} |
| `desktopPssKb` | {'int': 1861} |
| `hostPssKb` | {'int': 1861} |
| `kind` | {'str': 1861} |
| `memAvailableKb` | {'int': 1861} |
| `memTotalKb` | {'int': 1861} |
| `otherPssKb` | {'int': 1861} |
| `processes` | {'int': 1861} |
| `pssFallbackProcesses` | {'int': 1861} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1861} |
| `boundedLogPssKb` | {'int': 1861} |
| `boxNodeOtherPssKb` | {'int': 1861} |
| `cookiePersistPssKb` | {'int': 1861} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1861} |
| `execDaemonWindowProcesses` | {'int': 1861} |
| `execDaemonWindowPssKb` | {'int': 1861} |
| `kind` | {'str': 1861} |
| `playwrightServerPssKb` | {'int': 1861} |
| `playwrightWorkerPssKb` | {'int': 1861} |
| `sandHostPssKb` | {'int': 1861} |
| `sessionSyncPssKb` | {'int': 1861} |
| `supervisorPssKb` | {'int': 1861} |
| `uaGovernorPssKb` | {'int': 1861} |
| `unrecognizedNodeProcesses` | {'int': 1861} |
| `unrecognizedNodePssKb` | {'int': 1861} |
| `webBotAuthPssKb` | {'int': 1861} |
| `windowRouterPssKb` | {'int': 1861} |
| `xfcePanelPssKb` | {'int': 1861} |
| `xvfbPssKb` | {'int': 1861} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 474} |
| `kind` | {'str': 474} |
| `source` | {'str': 474} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1861 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

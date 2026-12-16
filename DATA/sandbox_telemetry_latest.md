# sandbox_telemetry_parse — 2026-12-16 12:32:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3623144 lines=7916
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3532 |
| `process_role_sample` | 3532 |
| `store_fuse_start` | 842 |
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
| `chromeBrowserPssKb` | {'int': 3532} |
| `chromeGpuPssKb` | {'int': 3532} |
| `chromeOtherPssKb` | {'int': 3532} |
| `chromeProcesses` | {'int': 3532} |
| `chromeProfiles` | {'int': 3532} |
| `chromeRendererMaxPssKb` | {'int': 3532} |
| `chromeRendererPssKb` | {'int': 3532} |
| `chromeRenderers` | {'int': 3532} |
| `chromeTabs` | {'int': 3532} |
| `chromeTabsProbedProfiles` | {'int': 3532} |
| `chromeUtilityPssKb` | {'int': 3532} |
| `desktopPssKb` | {'int': 3532} |
| `hostPssKb` | {'int': 3532} |
| `kind` | {'str': 3532} |
| `memAvailableKb` | {'int': 3532} |
| `memTotalKb` | {'int': 3532} |
| `otherPssKb` | {'int': 3532} |
| `processes` | {'int': 3532} |
| `pssFallbackProcesses` | {'int': 3532} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3532} |
| `boundedLogPssKb` | {'int': 3532} |
| `boxNodeOtherPssKb` | {'int': 3532} |
| `cookiePersistPssKb` | {'int': 3532} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3532} |
| `execDaemonWindowProcesses` | {'int': 3532} |
| `execDaemonWindowPssKb` | {'int': 3532} |
| `kind` | {'str': 3532} |
| `playwrightServerPssKb` | {'int': 3532} |
| `playwrightWorkerPssKb` | {'int': 3532} |
| `sandHostPssKb` | {'int': 3532} |
| `sessionSyncPssKb` | {'int': 3532} |
| `supervisorPssKb` | {'int': 3532} |
| `uaGovernorPssKb` | {'int': 3532} |
| `unrecognizedNodeProcesses` | {'int': 3532} |
| `unrecognizedNodePssKb` | {'int': 3532} |
| `webBotAuthPssKb` | {'int': 3532} |
| `windowRouterPssKb` | {'int': 3532} |
| `xfcePanelPssKb` | {'int': 3532} |
| `xvfbPssKb` | {'int': 3532} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 842} |
| `kind` | {'str': 842} |
| `source` | {'str': 842} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3532 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

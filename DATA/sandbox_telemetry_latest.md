# sandbox_telemetry_parse — 2026-12-22 09:04:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7423650 lines=16101
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7244 |
| `process_role_sample` | 7244 |
| `store_fuse_start` | 1601 |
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
| `chromeBrowserPssKb` | {'int': 7244} |
| `chromeGpuPssKb` | {'int': 7244} |
| `chromeOtherPssKb` | {'int': 7244} |
| `chromeProcesses` | {'int': 7244} |
| `chromeProfiles` | {'int': 7244} |
| `chromeRendererMaxPssKb` | {'int': 7244} |
| `chromeRendererPssKb` | {'int': 7244} |
| `chromeRenderers` | {'int': 7244} |
| `chromeTabs` | {'int': 7244} |
| `chromeTabsProbedProfiles` | {'int': 7244} |
| `chromeUtilityPssKb` | {'int': 7244} |
| `desktopPssKb` | {'int': 7244} |
| `hostPssKb` | {'int': 7244} |
| `kind` | {'str': 7244} |
| `memAvailableKb` | {'int': 7244} |
| `memTotalKb` | {'int': 7244} |
| `otherPssKb` | {'int': 7244} |
| `processes` | {'int': 7244} |
| `pssFallbackProcesses` | {'int': 7244} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7244} |
| `boundedLogPssKb` | {'int': 7244} |
| `boxNodeOtherPssKb` | {'int': 7244} |
| `cookiePersistPssKb` | {'int': 7244} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7244} |
| `execDaemonWindowProcesses` | {'int': 7244} |
| `execDaemonWindowPssKb` | {'int': 7244} |
| `kind` | {'str': 7244} |
| `playwrightServerPssKb` | {'int': 7244} |
| `playwrightWorkerPssKb` | {'int': 7244} |
| `sandHostPssKb` | {'int': 7244} |
| `sessionSyncPssKb` | {'int': 7244} |
| `supervisorPssKb` | {'int': 7244} |
| `uaGovernorPssKb` | {'int': 7244} |
| `unrecognizedNodeProcesses` | {'int': 7244} |
| `unrecognizedNodePssKb` | {'int': 7244} |
| `webBotAuthPssKb` | {'int': 7244} |
| `windowRouterPssKb` | {'int': 7244} |
| `xfcePanelPssKb` | {'int': 7244} |
| `xvfbPssKb` | {'int': 7244} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1601} |
| `kind` | {'str': 1601} |
| `source` | {'str': 1601} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7244 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

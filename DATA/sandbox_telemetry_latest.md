# sandbox_telemetry_parse — 2026-12-14 19:50:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1877405 lines=4139
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1833 |
| `process_role_sample` | 1833 |
| `store_fuse_start` | 465 |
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
| `chromeBrowserPssKb` | {'int': 1833} |
| `chromeGpuPssKb` | {'int': 1833} |
| `chromeOtherPssKb` | {'int': 1833} |
| `chromeProcesses` | {'int': 1833} |
| `chromeProfiles` | {'int': 1833} |
| `chromeRendererMaxPssKb` | {'int': 1833} |
| `chromeRendererPssKb` | {'int': 1833} |
| `chromeRenderers` | {'int': 1833} |
| `chromeTabs` | {'int': 1833} |
| `chromeTabsProbedProfiles` | {'int': 1833} |
| `chromeUtilityPssKb` | {'int': 1833} |
| `desktopPssKb` | {'int': 1833} |
| `hostPssKb` | {'int': 1833} |
| `kind` | {'str': 1833} |
| `memAvailableKb` | {'int': 1833} |
| `memTotalKb` | {'int': 1833} |
| `otherPssKb` | {'int': 1833} |
| `processes` | {'int': 1833} |
| `pssFallbackProcesses` | {'int': 1833} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1833} |
| `boundedLogPssKb` | {'int': 1833} |
| `boxNodeOtherPssKb` | {'int': 1833} |
| `cookiePersistPssKb` | {'int': 1833} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1833} |
| `execDaemonWindowProcesses` | {'int': 1833} |
| `execDaemonWindowPssKb` | {'int': 1833} |
| `kind` | {'str': 1833} |
| `playwrightServerPssKb` | {'int': 1833} |
| `playwrightWorkerPssKb` | {'int': 1833} |
| `sandHostPssKb` | {'int': 1833} |
| `sessionSyncPssKb` | {'int': 1833} |
| `supervisorPssKb` | {'int': 1833} |
| `uaGovernorPssKb` | {'int': 1833} |
| `unrecognizedNodeProcesses` | {'int': 1833} |
| `unrecognizedNodePssKb` | {'int': 1833} |
| `webBotAuthPssKb` | {'int': 1833} |
| `windowRouterPssKb` | {'int': 1833} |
| `xfcePanelPssKb` | {'int': 1833} |
| `xvfbPssKb` | {'int': 1833} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 465} |
| `kind` | {'str': 465} |
| `source` | {'str': 465} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1833 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

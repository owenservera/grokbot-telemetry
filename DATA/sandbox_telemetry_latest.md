# sandbox_telemetry_parse — 2026-12-22 10:28:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7473231 lines=16211
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7292 |
| `process_role_sample` | 7292 |
| `store_fuse_start` | 1615 |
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
| `chromeBrowserPssKb` | {'int': 7292} |
| `chromeGpuPssKb` | {'int': 7292} |
| `chromeOtherPssKb` | {'int': 7292} |
| `chromeProcesses` | {'int': 7292} |
| `chromeProfiles` | {'int': 7292} |
| `chromeRendererMaxPssKb` | {'int': 7292} |
| `chromeRendererPssKb` | {'int': 7292} |
| `chromeRenderers` | {'int': 7292} |
| `chromeTabs` | {'int': 7292} |
| `chromeTabsProbedProfiles` | {'int': 7292} |
| `chromeUtilityPssKb` | {'int': 7292} |
| `desktopPssKb` | {'int': 7292} |
| `hostPssKb` | {'int': 7292} |
| `kind` | {'str': 7292} |
| `memAvailableKb` | {'int': 7292} |
| `memTotalKb` | {'int': 7292} |
| `otherPssKb` | {'int': 7292} |
| `processes` | {'int': 7292} |
| `pssFallbackProcesses` | {'int': 7292} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7292} |
| `boundedLogPssKb` | {'int': 7292} |
| `boxNodeOtherPssKb` | {'int': 7292} |
| `cookiePersistPssKb` | {'int': 7292} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7292} |
| `execDaemonWindowProcesses` | {'int': 7292} |
| `execDaemonWindowPssKb` | {'int': 7292} |
| `kind` | {'str': 7292} |
| `playwrightServerPssKb` | {'int': 7292} |
| `playwrightWorkerPssKb` | {'int': 7292} |
| `sandHostPssKb` | {'int': 7292} |
| `sessionSyncPssKb` | {'int': 7292} |
| `supervisorPssKb` | {'int': 7292} |
| `uaGovernorPssKb` | {'int': 7292} |
| `unrecognizedNodeProcesses` | {'int': 7292} |
| `unrecognizedNodePssKb` | {'int': 7292} |
| `webBotAuthPssKb` | {'int': 7292} |
| `windowRouterPssKb` | {'int': 7292} |
| `xfcePanelPssKb` | {'int': 7292} |
| `xvfbPssKb` | {'int': 7292} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1615} |
| `kind` | {'str': 1615} |
| `source` | {'str': 1615} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7292 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-22 11:50:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7526797 lines=16328
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7344 |
| `process_role_sample` | 7344 |
| `store_fuse_start` | 1628 |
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
| `chromeBrowserPssKb` | {'int': 7344} |
| `chromeGpuPssKb` | {'int': 7344} |
| `chromeOtherPssKb` | {'int': 7344} |
| `chromeProcesses` | {'int': 7344} |
| `chromeProfiles` | {'int': 7344} |
| `chromeRendererMaxPssKb` | {'int': 7344} |
| `chromeRendererPssKb` | {'int': 7344} |
| `chromeRenderers` | {'int': 7344} |
| `chromeTabs` | {'int': 7344} |
| `chromeTabsProbedProfiles` | {'int': 7344} |
| `chromeUtilityPssKb` | {'int': 7344} |
| `desktopPssKb` | {'int': 7344} |
| `hostPssKb` | {'int': 7344} |
| `kind` | {'str': 7344} |
| `memAvailableKb` | {'int': 7344} |
| `memTotalKb` | {'int': 7344} |
| `otherPssKb` | {'int': 7344} |
| `processes` | {'int': 7344} |
| `pssFallbackProcesses` | {'int': 7344} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7344} |
| `boundedLogPssKb` | {'int': 7344} |
| `boxNodeOtherPssKb` | {'int': 7344} |
| `cookiePersistPssKb` | {'int': 7344} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7344} |
| `execDaemonWindowProcesses` | {'int': 7344} |
| `execDaemonWindowPssKb` | {'int': 7344} |
| `kind` | {'str': 7344} |
| `playwrightServerPssKb` | {'int': 7344} |
| `playwrightWorkerPssKb` | {'int': 7344} |
| `sandHostPssKb` | {'int': 7344} |
| `sessionSyncPssKb` | {'int': 7344} |
| `supervisorPssKb` | {'int': 7344} |
| `uaGovernorPssKb` | {'int': 7344} |
| `unrecognizedNodeProcesses` | {'int': 7344} |
| `unrecognizedNodePssKb` | {'int': 7344} |
| `webBotAuthPssKb` | {'int': 7344} |
| `windowRouterPssKb` | {'int': 7344} |
| `xfcePanelPssKb` | {'int': 7344} |
| `xvfbPssKb` | {'int': 7344} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1628} |
| `kind` | {'str': 1628} |
| `source` | {'str': 1628} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7344 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

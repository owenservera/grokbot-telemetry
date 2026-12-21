# sandbox_telemetry_parse — 2026-12-22 00:57:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7082423 lines=15357
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6911 |
| `process_role_sample` | 6911 |
| `store_fuse_start` | 1523 |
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
| `chromeBrowserPssKb` | {'int': 6911} |
| `chromeGpuPssKb` | {'int': 6911} |
| `chromeOtherPssKb` | {'int': 6911} |
| `chromeProcesses` | {'int': 6911} |
| `chromeProfiles` | {'int': 6911} |
| `chromeRendererMaxPssKb` | {'int': 6911} |
| `chromeRendererPssKb` | {'int': 6911} |
| `chromeRenderers` | {'int': 6911} |
| `chromeTabs` | {'int': 6911} |
| `chromeTabsProbedProfiles` | {'int': 6911} |
| `chromeUtilityPssKb` | {'int': 6911} |
| `desktopPssKb` | {'int': 6911} |
| `hostPssKb` | {'int': 6911} |
| `kind` | {'str': 6911} |
| `memAvailableKb` | {'int': 6911} |
| `memTotalKb` | {'int': 6911} |
| `otherPssKb` | {'int': 6911} |
| `processes` | {'int': 6911} |
| `pssFallbackProcesses` | {'int': 6911} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6911} |
| `boundedLogPssKb` | {'int': 6911} |
| `boxNodeOtherPssKb` | {'int': 6911} |
| `cookiePersistPssKb` | {'int': 6911} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6911} |
| `execDaemonWindowProcesses` | {'int': 6911} |
| `execDaemonWindowPssKb` | {'int': 6911} |
| `kind` | {'str': 6911} |
| `playwrightServerPssKb` | {'int': 6911} |
| `playwrightWorkerPssKb` | {'int': 6911} |
| `sandHostPssKb` | {'int': 6911} |
| `sessionSyncPssKb` | {'int': 6911} |
| `supervisorPssKb` | {'int': 6911} |
| `uaGovernorPssKb` | {'int': 6911} |
| `unrecognizedNodeProcesses` | {'int': 6911} |
| `unrecognizedNodePssKb` | {'int': 6911} |
| `webBotAuthPssKb` | {'int': 6911} |
| `windowRouterPssKb` | {'int': 6911} |
| `xfcePanelPssKb` | {'int': 6911} |
| `xvfbPssKb` | {'int': 6911} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1523} |
| `kind` | {'str': 1523} |
| `source` | {'str': 1523} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6911 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

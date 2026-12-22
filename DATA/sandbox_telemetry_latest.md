# sandbox_telemetry_parse — 2026-12-22 11:46:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7523690 lines=16321
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7341 |
| `process_role_sample` | 7341 |
| `store_fuse_start` | 1627 |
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
| `chromeBrowserPssKb` | {'int': 7341} |
| `chromeGpuPssKb` | {'int': 7341} |
| `chromeOtherPssKb` | {'int': 7341} |
| `chromeProcesses` | {'int': 7341} |
| `chromeProfiles` | {'int': 7341} |
| `chromeRendererMaxPssKb` | {'int': 7341} |
| `chromeRendererPssKb` | {'int': 7341} |
| `chromeRenderers` | {'int': 7341} |
| `chromeTabs` | {'int': 7341} |
| `chromeTabsProbedProfiles` | {'int': 7341} |
| `chromeUtilityPssKb` | {'int': 7341} |
| `desktopPssKb` | {'int': 7341} |
| `hostPssKb` | {'int': 7341} |
| `kind` | {'str': 7341} |
| `memAvailableKb` | {'int': 7341} |
| `memTotalKb` | {'int': 7341} |
| `otherPssKb` | {'int': 7341} |
| `processes` | {'int': 7341} |
| `pssFallbackProcesses` | {'int': 7341} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7341} |
| `boundedLogPssKb` | {'int': 7341} |
| `boxNodeOtherPssKb` | {'int': 7341} |
| `cookiePersistPssKb` | {'int': 7341} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7341} |
| `execDaemonWindowProcesses` | {'int': 7341} |
| `execDaemonWindowPssKb` | {'int': 7341} |
| `kind` | {'str': 7341} |
| `playwrightServerPssKb` | {'int': 7341} |
| `playwrightWorkerPssKb` | {'int': 7341} |
| `sandHostPssKb` | {'int': 7341} |
| `sessionSyncPssKb` | {'int': 7341} |
| `supervisorPssKb` | {'int': 7341} |
| `uaGovernorPssKb` | {'int': 7341} |
| `unrecognizedNodeProcesses` | {'int': 7341} |
| `unrecognizedNodePssKb` | {'int': 7341} |
| `webBotAuthPssKb` | {'int': 7341} |
| `windowRouterPssKb` | {'int': 7341} |
| `xfcePanelPssKb` | {'int': 7341} |
| `xvfbPssKb` | {'int': 7341} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1627} |
| `kind` | {'str': 1627} |
| `source` | {'str': 1627} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7341 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-22 19:15:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7828074 lines=16981
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7637 |
| `process_role_sample` | 7637 |
| `store_fuse_start` | 1695 |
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
| `chromeBrowserPssKb` | {'int': 7637} |
| `chromeGpuPssKb` | {'int': 7637} |
| `chromeOtherPssKb` | {'int': 7637} |
| `chromeProcesses` | {'int': 7637} |
| `chromeProfiles` | {'int': 7637} |
| `chromeRendererMaxPssKb` | {'int': 7637} |
| `chromeRendererPssKb` | {'int': 7637} |
| `chromeRenderers` | {'int': 7637} |
| `chromeTabs` | {'int': 7637} |
| `chromeTabsProbedProfiles` | {'int': 7637} |
| `chromeUtilityPssKb` | {'int': 7637} |
| `desktopPssKb` | {'int': 7637} |
| `hostPssKb` | {'int': 7637} |
| `kind` | {'str': 7637} |
| `memAvailableKb` | {'int': 7637} |
| `memTotalKb` | {'int': 7637} |
| `otherPssKb` | {'int': 7637} |
| `processes` | {'int': 7637} |
| `pssFallbackProcesses` | {'int': 7637} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7637} |
| `boundedLogPssKb` | {'int': 7637} |
| `boxNodeOtherPssKb` | {'int': 7637} |
| `cookiePersistPssKb` | {'int': 7637} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7637} |
| `execDaemonWindowProcesses` | {'int': 7637} |
| `execDaemonWindowPssKb` | {'int': 7637} |
| `kind` | {'str': 7637} |
| `playwrightServerPssKb` | {'int': 7637} |
| `playwrightWorkerPssKb` | {'int': 7637} |
| `sandHostPssKb` | {'int': 7637} |
| `sessionSyncPssKb` | {'int': 7637} |
| `supervisorPssKb` | {'int': 7637} |
| `uaGovernorPssKb` | {'int': 7637} |
| `unrecognizedNodeProcesses` | {'int': 7637} |
| `unrecognizedNodePssKb` | {'int': 7637} |
| `webBotAuthPssKb` | {'int': 7637} |
| `windowRouterPssKb` | {'int': 7637} |
| `xfcePanelPssKb` | {'int': 7637} |
| `xvfbPssKb` | {'int': 7637} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1695} |
| `kind` | {'str': 1695} |
| `source` | {'str': 1695} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7637 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

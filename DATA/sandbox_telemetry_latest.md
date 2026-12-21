# sandbox_telemetry_parse — 2026-12-21 19:28:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6840685 lines=14838
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6674 |
| `process_role_sample` | 6674 |
| `store_fuse_start` | 1478 |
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
| `chromeBrowserPssKb` | {'int': 6674} |
| `chromeGpuPssKb` | {'int': 6674} |
| `chromeOtherPssKb` | {'int': 6674} |
| `chromeProcesses` | {'int': 6674} |
| `chromeProfiles` | {'int': 6674} |
| `chromeRendererMaxPssKb` | {'int': 6674} |
| `chromeRendererPssKb` | {'int': 6674} |
| `chromeRenderers` | {'int': 6674} |
| `chromeTabs` | {'int': 6674} |
| `chromeTabsProbedProfiles` | {'int': 6674} |
| `chromeUtilityPssKb` | {'int': 6674} |
| `desktopPssKb` | {'int': 6674} |
| `hostPssKb` | {'int': 6674} |
| `kind` | {'str': 6674} |
| `memAvailableKb` | {'int': 6674} |
| `memTotalKb` | {'int': 6674} |
| `otherPssKb` | {'int': 6674} |
| `processes` | {'int': 6674} |
| `pssFallbackProcesses` | {'int': 6674} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6674} |
| `boundedLogPssKb` | {'int': 6674} |
| `boxNodeOtherPssKb` | {'int': 6674} |
| `cookiePersistPssKb` | {'int': 6674} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6674} |
| `execDaemonWindowProcesses` | {'int': 6674} |
| `execDaemonWindowPssKb` | {'int': 6674} |
| `kind` | {'str': 6674} |
| `playwrightServerPssKb` | {'int': 6674} |
| `playwrightWorkerPssKb` | {'int': 6674} |
| `sandHostPssKb` | {'int': 6674} |
| `sessionSyncPssKb` | {'int': 6674} |
| `supervisorPssKb` | {'int': 6674} |
| `uaGovernorPssKb` | {'int': 6674} |
| `unrecognizedNodeProcesses` | {'int': 6674} |
| `unrecognizedNodePssKb` | {'int': 6674} |
| `webBotAuthPssKb` | {'int': 6674} |
| `windowRouterPssKb` | {'int': 6674} |
| `xfcePanelPssKb` | {'int': 6674} |
| `xvfbPssKb` | {'int': 6674} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1478} |
| `kind` | {'str': 1478} |
| `source` | {'str': 1478} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6674 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

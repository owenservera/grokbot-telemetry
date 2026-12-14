# sandbox_telemetry_parse — 2026-12-14 18:55:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1838340 lines=4054
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1795 |
| `process_role_sample` | 1795 |
| `store_fuse_start` | 456 |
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
| `chromeBrowserPssKb` | {'int': 1795} |
| `chromeGpuPssKb` | {'int': 1795} |
| `chromeOtherPssKb` | {'int': 1795} |
| `chromeProcesses` | {'int': 1795} |
| `chromeProfiles` | {'int': 1795} |
| `chromeRendererMaxPssKb` | {'int': 1795} |
| `chromeRendererPssKb` | {'int': 1795} |
| `chromeRenderers` | {'int': 1795} |
| `chromeTabs` | {'int': 1795} |
| `chromeTabsProbedProfiles` | {'int': 1795} |
| `chromeUtilityPssKb` | {'int': 1795} |
| `desktopPssKb` | {'int': 1795} |
| `hostPssKb` | {'int': 1795} |
| `kind` | {'str': 1795} |
| `memAvailableKb` | {'int': 1795} |
| `memTotalKb` | {'int': 1795} |
| `otherPssKb` | {'int': 1795} |
| `processes` | {'int': 1795} |
| `pssFallbackProcesses` | {'int': 1795} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1795} |
| `boundedLogPssKb` | {'int': 1795} |
| `boxNodeOtherPssKb` | {'int': 1795} |
| `cookiePersistPssKb` | {'int': 1795} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1795} |
| `execDaemonWindowProcesses` | {'int': 1795} |
| `execDaemonWindowPssKb` | {'int': 1795} |
| `kind` | {'str': 1795} |
| `playwrightServerPssKb` | {'int': 1795} |
| `playwrightWorkerPssKb` | {'int': 1795} |
| `sandHostPssKb` | {'int': 1795} |
| `sessionSyncPssKb` | {'int': 1795} |
| `supervisorPssKb` | {'int': 1795} |
| `uaGovernorPssKb` | {'int': 1795} |
| `unrecognizedNodeProcesses` | {'int': 1795} |
| `unrecognizedNodePssKb` | {'int': 1795} |
| `webBotAuthPssKb` | {'int': 1795} |
| `windowRouterPssKb` | {'int': 1795} |
| `xfcePanelPssKb` | {'int': 1795} |
| `xvfbPssKb` | {'int': 1795} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 456} |
| `kind` | {'str': 456} |
| `source` | {'str': 456} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1795 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

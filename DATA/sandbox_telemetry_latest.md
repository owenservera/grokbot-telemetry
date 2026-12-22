# sandbox_telemetry_parse — 2026-12-22 05:24:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7272624 lines=15771
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7097 |
| `process_role_sample` | 7097 |
| `store_fuse_start` | 1565 |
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
| `chromeBrowserPssKb` | {'int': 7097} |
| `chromeGpuPssKb` | {'int': 7097} |
| `chromeOtherPssKb` | {'int': 7097} |
| `chromeProcesses` | {'int': 7097} |
| `chromeProfiles` | {'int': 7097} |
| `chromeRendererMaxPssKb` | {'int': 7097} |
| `chromeRendererPssKb` | {'int': 7097} |
| `chromeRenderers` | {'int': 7097} |
| `chromeTabs` | {'int': 7097} |
| `chromeTabsProbedProfiles` | {'int': 7097} |
| `chromeUtilityPssKb` | {'int': 7097} |
| `desktopPssKb` | {'int': 7097} |
| `hostPssKb` | {'int': 7097} |
| `kind` | {'str': 7097} |
| `memAvailableKb` | {'int': 7097} |
| `memTotalKb` | {'int': 7097} |
| `otherPssKb` | {'int': 7097} |
| `processes` | {'int': 7097} |
| `pssFallbackProcesses` | {'int': 7097} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7097} |
| `boundedLogPssKb` | {'int': 7097} |
| `boxNodeOtherPssKb` | {'int': 7097} |
| `cookiePersistPssKb` | {'int': 7097} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7097} |
| `execDaemonWindowProcesses` | {'int': 7097} |
| `execDaemonWindowPssKb` | {'int': 7097} |
| `kind` | {'str': 7097} |
| `playwrightServerPssKb` | {'int': 7097} |
| `playwrightWorkerPssKb` | {'int': 7097} |
| `sandHostPssKb` | {'int': 7097} |
| `sessionSyncPssKb` | {'int': 7097} |
| `supervisorPssKb` | {'int': 7097} |
| `uaGovernorPssKb` | {'int': 7097} |
| `unrecognizedNodeProcesses` | {'int': 7097} |
| `unrecognizedNodePssKb` | {'int': 7097} |
| `webBotAuthPssKb` | {'int': 7097} |
| `windowRouterPssKb` | {'int': 7097} |
| `xfcePanelPssKb` | {'int': 7097} |
| `xvfbPssKb` | {'int': 7097} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1565} |
| `kind` | {'str': 1565} |
| `source` | {'str': 1565} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7097 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

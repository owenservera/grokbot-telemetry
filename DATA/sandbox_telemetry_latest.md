# sandbox_telemetry_parse — 2026-12-18 08:36:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5631760 lines=12216
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5492 |
| `process_role_sample` | 5492 |
| `store_fuse_start` | 1222 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 5492} |
| `chromeGpuPssKb` | {'int': 5492} |
| `chromeOtherPssKb` | {'int': 5492} |
| `chromeProcesses` | {'int': 5492} |
| `chromeProfiles` | {'int': 5492} |
| `chromeRendererMaxPssKb` | {'int': 5492} |
| `chromeRendererPssKb` | {'int': 5492} |
| `chromeRenderers` | {'int': 5492} |
| `chromeTabs` | {'int': 5492} |
| `chromeTabsProbedProfiles` | {'int': 5492} |
| `chromeUtilityPssKb` | {'int': 5492} |
| `desktopPssKb` | {'int': 5492} |
| `hostPssKb` | {'int': 5492} |
| `kind` | {'str': 5492} |
| `memAvailableKb` | {'int': 5492} |
| `memTotalKb` | {'int': 5492} |
| `otherPssKb` | {'int': 5492} |
| `processes` | {'int': 5492} |
| `pssFallbackProcesses` | {'int': 5492} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5492} |
| `boundedLogPssKb` | {'int': 5492} |
| `boxNodeOtherPssKb` | {'int': 5492} |
| `cookiePersistPssKb` | {'int': 5492} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5492} |
| `execDaemonWindowProcesses` | {'int': 5492} |
| `execDaemonWindowPssKb` | {'int': 5492} |
| `kind` | {'str': 5492} |
| `playwrightServerPssKb` | {'int': 5492} |
| `playwrightWorkerPssKb` | {'int': 5492} |
| `sandHostPssKb` | {'int': 5492} |
| `sessionSyncPssKb` | {'int': 5492} |
| `supervisorPssKb` | {'int': 5492} |
| `uaGovernorPssKb` | {'int': 5492} |
| `unrecognizedNodeProcesses` | {'int': 5492} |
| `unrecognizedNodePssKb` | {'int': 5492} |
| `webBotAuthPssKb` | {'int': 5492} |
| `windowRouterPssKb` | {'int': 5492} |
| `xfcePanelPssKb` | {'int': 5492} |
| `xvfbPssKb` | {'int': 5492} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1222} |
| `kind` | {'str': 1222} |
| `source` | {'str': 1222} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5492 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

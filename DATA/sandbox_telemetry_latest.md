# sandbox_telemetry_parse — 2026-12-18 11:04:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5742838 lines=12452
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5601 |
| `process_role_sample` | 5601 |
| `store_fuse_start` | 1240 |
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
| `chromeBrowserPssKb` | {'int': 5601} |
| `chromeGpuPssKb` | {'int': 5601} |
| `chromeOtherPssKb` | {'int': 5601} |
| `chromeProcesses` | {'int': 5601} |
| `chromeProfiles` | {'int': 5601} |
| `chromeRendererMaxPssKb` | {'int': 5601} |
| `chromeRendererPssKb` | {'int': 5601} |
| `chromeRenderers` | {'int': 5601} |
| `chromeTabs` | {'int': 5601} |
| `chromeTabsProbedProfiles` | {'int': 5601} |
| `chromeUtilityPssKb` | {'int': 5601} |
| `desktopPssKb` | {'int': 5601} |
| `hostPssKb` | {'int': 5601} |
| `kind` | {'str': 5601} |
| `memAvailableKb` | {'int': 5601} |
| `memTotalKb` | {'int': 5601} |
| `otherPssKb` | {'int': 5601} |
| `processes` | {'int': 5601} |
| `pssFallbackProcesses` | {'int': 5601} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5601} |
| `boundedLogPssKb` | {'int': 5601} |
| `boxNodeOtherPssKb` | {'int': 5601} |
| `cookiePersistPssKb` | {'int': 5601} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5601} |
| `execDaemonWindowProcesses` | {'int': 5601} |
| `execDaemonWindowPssKb` | {'int': 5601} |
| `kind` | {'str': 5601} |
| `playwrightServerPssKb` | {'int': 5601} |
| `playwrightWorkerPssKb` | {'int': 5601} |
| `sandHostPssKb` | {'int': 5601} |
| `sessionSyncPssKb` | {'int': 5601} |
| `supervisorPssKb` | {'int': 5601} |
| `uaGovernorPssKb` | {'int': 5601} |
| `unrecognizedNodeProcesses` | {'int': 5601} |
| `unrecognizedNodePssKb` | {'int': 5601} |
| `webBotAuthPssKb` | {'int': 5601} |
| `windowRouterPssKb` | {'int': 5601} |
| `xfcePanelPssKb` | {'int': 5601} |
| `xvfbPssKb` | {'int': 5601} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1240} |
| `kind` | {'str': 1240} |
| `source` | {'str': 1240} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5601 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-22 17:30:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7760139 lines=16833
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7571 |
| `process_role_sample` | 7571 |
| `store_fuse_start` | 1679 |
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
| `chromeBrowserPssKb` | {'int': 7571} |
| `chromeGpuPssKb` | {'int': 7571} |
| `chromeOtherPssKb` | {'int': 7571} |
| `chromeProcesses` | {'int': 7571} |
| `chromeProfiles` | {'int': 7571} |
| `chromeRendererMaxPssKb` | {'int': 7571} |
| `chromeRendererPssKb` | {'int': 7571} |
| `chromeRenderers` | {'int': 7571} |
| `chromeTabs` | {'int': 7571} |
| `chromeTabsProbedProfiles` | {'int': 7571} |
| `chromeUtilityPssKb` | {'int': 7571} |
| `desktopPssKb` | {'int': 7571} |
| `hostPssKb` | {'int': 7571} |
| `kind` | {'str': 7571} |
| `memAvailableKb` | {'int': 7571} |
| `memTotalKb` | {'int': 7571} |
| `otherPssKb` | {'int': 7571} |
| `processes` | {'int': 7571} |
| `pssFallbackProcesses` | {'int': 7571} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7571} |
| `boundedLogPssKb` | {'int': 7571} |
| `boxNodeOtherPssKb` | {'int': 7571} |
| `cookiePersistPssKb` | {'int': 7571} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7571} |
| `execDaemonWindowProcesses` | {'int': 7571} |
| `execDaemonWindowPssKb` | {'int': 7571} |
| `kind` | {'str': 7571} |
| `playwrightServerPssKb` | {'int': 7571} |
| `playwrightWorkerPssKb` | {'int': 7571} |
| `sandHostPssKb` | {'int': 7571} |
| `sessionSyncPssKb` | {'int': 7571} |
| `supervisorPssKb` | {'int': 7571} |
| `uaGovernorPssKb` | {'int': 7571} |
| `unrecognizedNodeProcesses` | {'int': 7571} |
| `unrecognizedNodePssKb` | {'int': 7571} |
| `webBotAuthPssKb` | {'int': 7571} |
| `windowRouterPssKb` | {'int': 7571} |
| `xfcePanelPssKb` | {'int': 7571} |
| `xvfbPssKb` | {'int': 7571} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1679} |
| `kind` | {'str': 1679} |
| `source` | {'str': 1679} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7571 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-22 06:00:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7301087 lines=15831
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7125 |
| `process_role_sample` | 7125 |
| `store_fuse_start` | 1569 |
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
| `chromeBrowserPssKb` | {'int': 7125} |
| `chromeGpuPssKb` | {'int': 7125} |
| `chromeOtherPssKb` | {'int': 7125} |
| `chromeProcesses` | {'int': 7125} |
| `chromeProfiles` | {'int': 7125} |
| `chromeRendererMaxPssKb` | {'int': 7125} |
| `chromeRendererPssKb` | {'int': 7125} |
| `chromeRenderers` | {'int': 7125} |
| `chromeTabs` | {'int': 7125} |
| `chromeTabsProbedProfiles` | {'int': 7125} |
| `chromeUtilityPssKb` | {'int': 7125} |
| `desktopPssKb` | {'int': 7125} |
| `hostPssKb` | {'int': 7125} |
| `kind` | {'str': 7125} |
| `memAvailableKb` | {'int': 7125} |
| `memTotalKb` | {'int': 7125} |
| `otherPssKb` | {'int': 7125} |
| `processes` | {'int': 7125} |
| `pssFallbackProcesses` | {'int': 7125} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7125} |
| `boundedLogPssKb` | {'int': 7125} |
| `boxNodeOtherPssKb` | {'int': 7125} |
| `cookiePersistPssKb` | {'int': 7125} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7125} |
| `execDaemonWindowProcesses` | {'int': 7125} |
| `execDaemonWindowPssKb` | {'int': 7125} |
| `kind` | {'str': 7125} |
| `playwrightServerPssKb` | {'int': 7125} |
| `playwrightWorkerPssKb` | {'int': 7125} |
| `sandHostPssKb` | {'int': 7125} |
| `sessionSyncPssKb` | {'int': 7125} |
| `supervisorPssKb` | {'int': 7125} |
| `uaGovernorPssKb` | {'int': 7125} |
| `unrecognizedNodeProcesses` | {'int': 7125} |
| `unrecognizedNodePssKb` | {'int': 7125} |
| `webBotAuthPssKb` | {'int': 7125} |
| `windowRouterPssKb` | {'int': 7125} |
| `xfcePanelPssKb` | {'int': 7125} |
| `xvfbPssKb` | {'int': 7125} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1569} |
| `kind` | {'str': 1569} |
| `source` | {'str': 1569} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7125 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

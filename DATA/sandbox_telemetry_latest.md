# sandbox_telemetry_parse — 2026-12-22 11:13:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7499973 lines=16269
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7318 |
| `process_role_sample` | 7318 |
| `store_fuse_start` | 1621 |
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
| `chromeBrowserPssKb` | {'int': 7318} |
| `chromeGpuPssKb` | {'int': 7318} |
| `chromeOtherPssKb` | {'int': 7318} |
| `chromeProcesses` | {'int': 7318} |
| `chromeProfiles` | {'int': 7318} |
| `chromeRendererMaxPssKb` | {'int': 7318} |
| `chromeRendererPssKb` | {'int': 7318} |
| `chromeRenderers` | {'int': 7318} |
| `chromeTabs` | {'int': 7318} |
| `chromeTabsProbedProfiles` | {'int': 7318} |
| `chromeUtilityPssKb` | {'int': 7318} |
| `desktopPssKb` | {'int': 7318} |
| `hostPssKb` | {'int': 7318} |
| `kind` | {'str': 7318} |
| `memAvailableKb` | {'int': 7318} |
| `memTotalKb` | {'int': 7318} |
| `otherPssKb` | {'int': 7318} |
| `processes` | {'int': 7318} |
| `pssFallbackProcesses` | {'int': 7318} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7318} |
| `boundedLogPssKb` | {'int': 7318} |
| `boxNodeOtherPssKb` | {'int': 7318} |
| `cookiePersistPssKb` | {'int': 7318} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7318} |
| `execDaemonWindowProcesses` | {'int': 7318} |
| `execDaemonWindowPssKb` | {'int': 7318} |
| `kind` | {'str': 7318} |
| `playwrightServerPssKb` | {'int': 7318} |
| `playwrightWorkerPssKb` | {'int': 7318} |
| `sandHostPssKb` | {'int': 7318} |
| `sessionSyncPssKb` | {'int': 7318} |
| `supervisorPssKb` | {'int': 7318} |
| `uaGovernorPssKb` | {'int': 7318} |
| `unrecognizedNodeProcesses` | {'int': 7318} |
| `unrecognizedNodePssKb` | {'int': 7318} |
| `webBotAuthPssKb` | {'int': 7318} |
| `windowRouterPssKb` | {'int': 7318} |
| `xfcePanelPssKb` | {'int': 7318} |
| `xvfbPssKb` | {'int': 7318} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1621} |
| `kind` | {'str': 1621} |
| `source` | {'str': 1621} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7318 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

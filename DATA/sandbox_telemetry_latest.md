# sandbox_telemetry_parse — 2026-12-19 02:50:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6397729 lines=13880
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6241 |
| `process_role_sample` | 6241 |
| `store_fuse_start` | 1388 |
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
| `chromeBrowserPssKb` | {'int': 6241} |
| `chromeGpuPssKb` | {'int': 6241} |
| `chromeOtherPssKb` | {'int': 6241} |
| `chromeProcesses` | {'int': 6241} |
| `chromeProfiles` | {'int': 6241} |
| `chromeRendererMaxPssKb` | {'int': 6241} |
| `chromeRendererPssKb` | {'int': 6241} |
| `chromeRenderers` | {'int': 6241} |
| `chromeTabs` | {'int': 6241} |
| `chromeTabsProbedProfiles` | {'int': 6241} |
| `chromeUtilityPssKb` | {'int': 6241} |
| `desktopPssKb` | {'int': 6241} |
| `hostPssKb` | {'int': 6241} |
| `kind` | {'str': 6241} |
| `memAvailableKb` | {'int': 6241} |
| `memTotalKb` | {'int': 6241} |
| `otherPssKb` | {'int': 6241} |
| `processes` | {'int': 6241} |
| `pssFallbackProcesses` | {'int': 6241} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6241} |
| `boundedLogPssKb` | {'int': 6241} |
| `boxNodeOtherPssKb` | {'int': 6241} |
| `cookiePersistPssKb` | {'int': 6241} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6241} |
| `execDaemonWindowProcesses` | {'int': 6241} |
| `execDaemonWindowPssKb` | {'int': 6241} |
| `kind` | {'str': 6241} |
| `playwrightServerPssKb` | {'int': 6241} |
| `playwrightWorkerPssKb` | {'int': 6241} |
| `sandHostPssKb` | {'int': 6241} |
| `sessionSyncPssKb` | {'int': 6241} |
| `supervisorPssKb` | {'int': 6241} |
| `uaGovernorPssKb` | {'int': 6241} |
| `unrecognizedNodeProcesses` | {'int': 6241} |
| `unrecognizedNodePssKb` | {'int': 6241} |
| `webBotAuthPssKb` | {'int': 6241} |
| `windowRouterPssKb` | {'int': 6241} |
| `xfcePanelPssKb` | {'int': 6241} |
| `xvfbPssKb` | {'int': 6241} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1388} |
| `kind` | {'str': 1388} |
| `source` | {'str': 1388} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6241 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

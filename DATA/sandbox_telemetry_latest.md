# sandbox_telemetry_parse — 2026-12-15 04:34:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2248793 lines=4939
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2195 |
| `process_role_sample` | 2195 |
| `store_fuse_start` | 541 |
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
| `chromeBrowserPssKb` | {'int': 2195} |
| `chromeGpuPssKb` | {'int': 2195} |
| `chromeOtherPssKb` | {'int': 2195} |
| `chromeProcesses` | {'int': 2195} |
| `chromeProfiles` | {'int': 2195} |
| `chromeRendererMaxPssKb` | {'int': 2195} |
| `chromeRendererPssKb` | {'int': 2195} |
| `chromeRenderers` | {'int': 2195} |
| `chromeTabs` | {'int': 2195} |
| `chromeTabsProbedProfiles` | {'int': 2195} |
| `chromeUtilityPssKb` | {'int': 2195} |
| `desktopPssKb` | {'int': 2195} |
| `hostPssKb` | {'int': 2195} |
| `kind` | {'str': 2195} |
| `memAvailableKb` | {'int': 2195} |
| `memTotalKb` | {'int': 2195} |
| `otherPssKb` | {'int': 2195} |
| `processes` | {'int': 2195} |
| `pssFallbackProcesses` | {'int': 2195} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2195} |
| `boundedLogPssKb` | {'int': 2195} |
| `boxNodeOtherPssKb` | {'int': 2195} |
| `cookiePersistPssKb` | {'int': 2195} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2195} |
| `execDaemonWindowProcesses` | {'int': 2195} |
| `execDaemonWindowPssKb` | {'int': 2195} |
| `kind` | {'str': 2195} |
| `playwrightServerPssKb` | {'int': 2195} |
| `playwrightWorkerPssKb` | {'int': 2195} |
| `sandHostPssKb` | {'int': 2195} |
| `sessionSyncPssKb` | {'int': 2195} |
| `supervisorPssKb` | {'int': 2195} |
| `uaGovernorPssKb` | {'int': 2195} |
| `unrecognizedNodeProcesses` | {'int': 2195} |
| `unrecognizedNodePssKb` | {'int': 2195} |
| `webBotAuthPssKb` | {'int': 2195} |
| `windowRouterPssKb` | {'int': 2195} |
| `xfcePanelPssKb` | {'int': 2195} |
| `xvfbPssKb` | {'int': 2195} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 541} |
| `kind` | {'str': 541} |
| `source` | {'str': 541} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2195 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

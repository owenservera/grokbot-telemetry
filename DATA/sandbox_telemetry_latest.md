# sandbox_telemetry_parse — 2026-12-16 14:28:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3712318 lines=8106
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3619 |
| `process_role_sample` | 3619 |
| `store_fuse_start` | 858 |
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
| `chromeBrowserPssKb` | {'int': 3619} |
| `chromeGpuPssKb` | {'int': 3619} |
| `chromeOtherPssKb` | {'int': 3619} |
| `chromeProcesses` | {'int': 3619} |
| `chromeProfiles` | {'int': 3619} |
| `chromeRendererMaxPssKb` | {'int': 3619} |
| `chromeRendererPssKb` | {'int': 3619} |
| `chromeRenderers` | {'int': 3619} |
| `chromeTabs` | {'int': 3619} |
| `chromeTabsProbedProfiles` | {'int': 3619} |
| `chromeUtilityPssKb` | {'int': 3619} |
| `desktopPssKb` | {'int': 3619} |
| `hostPssKb` | {'int': 3619} |
| `kind` | {'str': 3619} |
| `memAvailableKb` | {'int': 3619} |
| `memTotalKb` | {'int': 3619} |
| `otherPssKb` | {'int': 3619} |
| `processes` | {'int': 3619} |
| `pssFallbackProcesses` | {'int': 3619} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3619} |
| `boundedLogPssKb` | {'int': 3619} |
| `boxNodeOtherPssKb` | {'int': 3619} |
| `cookiePersistPssKb` | {'int': 3619} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3619} |
| `execDaemonWindowProcesses` | {'int': 3619} |
| `execDaemonWindowPssKb` | {'int': 3619} |
| `kind` | {'str': 3619} |
| `playwrightServerPssKb` | {'int': 3619} |
| `playwrightWorkerPssKb` | {'int': 3619} |
| `sandHostPssKb` | {'int': 3619} |
| `sessionSyncPssKb` | {'int': 3619} |
| `supervisorPssKb` | {'int': 3619} |
| `uaGovernorPssKb` | {'int': 3619} |
| `unrecognizedNodeProcesses` | {'int': 3619} |
| `unrecognizedNodePssKb` | {'int': 3619} |
| `webBotAuthPssKb` | {'int': 3619} |
| `windowRouterPssKb` | {'int': 3619} |
| `xfcePanelPssKb` | {'int': 3619} |
| `xvfbPssKb` | {'int': 3619} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 858} |
| `kind` | {'str': 858} |
| `source` | {'str': 858} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3619 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

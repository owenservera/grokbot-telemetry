# sandbox_telemetry_parse — 2026-12-18 03:15:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5390020 lines=11697
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5255 |
| `process_role_sample` | 5255 |
| `store_fuse_start` | 1177 |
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
| `chromeBrowserPssKb` | {'int': 5255} |
| `chromeGpuPssKb` | {'int': 5255} |
| `chromeOtherPssKb` | {'int': 5255} |
| `chromeProcesses` | {'int': 5255} |
| `chromeProfiles` | {'int': 5255} |
| `chromeRendererMaxPssKb` | {'int': 5255} |
| `chromeRendererPssKb` | {'int': 5255} |
| `chromeRenderers` | {'int': 5255} |
| `chromeTabs` | {'int': 5255} |
| `chromeTabsProbedProfiles` | {'int': 5255} |
| `chromeUtilityPssKb` | {'int': 5255} |
| `desktopPssKb` | {'int': 5255} |
| `hostPssKb` | {'int': 5255} |
| `kind` | {'str': 5255} |
| `memAvailableKb` | {'int': 5255} |
| `memTotalKb` | {'int': 5255} |
| `otherPssKb` | {'int': 5255} |
| `processes` | {'int': 5255} |
| `pssFallbackProcesses` | {'int': 5255} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5255} |
| `boundedLogPssKb` | {'int': 5255} |
| `boxNodeOtherPssKb` | {'int': 5255} |
| `cookiePersistPssKb` | {'int': 5255} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5255} |
| `execDaemonWindowProcesses` | {'int': 5255} |
| `execDaemonWindowPssKb` | {'int': 5255} |
| `kind` | {'str': 5255} |
| `playwrightServerPssKb` | {'int': 5255} |
| `playwrightWorkerPssKb` | {'int': 5255} |
| `sandHostPssKb` | {'int': 5255} |
| `sessionSyncPssKb` | {'int': 5255} |
| `supervisorPssKb` | {'int': 5255} |
| `uaGovernorPssKb` | {'int': 5255} |
| `unrecognizedNodeProcesses` | {'int': 5255} |
| `unrecognizedNodePssKb` | {'int': 5255} |
| `webBotAuthPssKb` | {'int': 5255} |
| `windowRouterPssKb` | {'int': 5255} |
| `xfcePanelPssKb` | {'int': 5255} |
| `xvfbPssKb` | {'int': 5255} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1177} |
| `kind` | {'str': 1177} |
| `source` | {'str': 1177} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5255 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

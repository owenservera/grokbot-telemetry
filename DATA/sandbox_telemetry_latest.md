# sandbox_telemetry_parse — 2026-12-17 23:52:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5247774 lines=11391
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5116 |
| `process_role_sample` | 5116 |
| `store_fuse_start` | 1149 |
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
| `chromeBrowserPssKb` | {'int': 5116} |
| `chromeGpuPssKb` | {'int': 5116} |
| `chromeOtherPssKb` | {'int': 5116} |
| `chromeProcesses` | {'int': 5116} |
| `chromeProfiles` | {'int': 5116} |
| `chromeRendererMaxPssKb` | {'int': 5116} |
| `chromeRendererPssKb` | {'int': 5116} |
| `chromeRenderers` | {'int': 5116} |
| `chromeTabs` | {'int': 5116} |
| `chromeTabsProbedProfiles` | {'int': 5116} |
| `chromeUtilityPssKb` | {'int': 5116} |
| `desktopPssKb` | {'int': 5116} |
| `hostPssKb` | {'int': 5116} |
| `kind` | {'str': 5116} |
| `memAvailableKb` | {'int': 5116} |
| `memTotalKb` | {'int': 5116} |
| `otherPssKb` | {'int': 5116} |
| `processes` | {'int': 5116} |
| `pssFallbackProcesses` | {'int': 5116} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5116} |
| `boundedLogPssKb` | {'int': 5116} |
| `boxNodeOtherPssKb` | {'int': 5116} |
| `cookiePersistPssKb` | {'int': 5116} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5116} |
| `execDaemonWindowProcesses` | {'int': 5116} |
| `execDaemonWindowPssKb` | {'int': 5116} |
| `kind` | {'str': 5116} |
| `playwrightServerPssKb` | {'int': 5116} |
| `playwrightWorkerPssKb` | {'int': 5116} |
| `sandHostPssKb` | {'int': 5116} |
| `sessionSyncPssKb` | {'int': 5116} |
| `supervisorPssKb` | {'int': 5116} |
| `uaGovernorPssKb` | {'int': 5116} |
| `unrecognizedNodeProcesses` | {'int': 5116} |
| `unrecognizedNodePssKb` | {'int': 5116} |
| `webBotAuthPssKb` | {'int': 5116} |
| `windowRouterPssKb` | {'int': 5116} |
| `xfcePanelPssKb` | {'int': 5116} |
| `xvfbPssKb` | {'int': 5116} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1149} |
| `kind` | {'str': 1149} |
| `source` | {'str': 1149} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5116 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

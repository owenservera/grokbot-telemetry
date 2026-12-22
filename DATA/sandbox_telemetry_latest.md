# sandbox_telemetry_parse — 2026-12-22 20:35:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7886723 lines=17108
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7694 |
| `process_role_sample` | 7694 |
| `store_fuse_start` | 1708 |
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
| `chromeBrowserPssKb` | {'int': 7694} |
| `chromeGpuPssKb` | {'int': 7694} |
| `chromeOtherPssKb` | {'int': 7694} |
| `chromeProcesses` | {'int': 7694} |
| `chromeProfiles` | {'int': 7694} |
| `chromeRendererMaxPssKb` | {'int': 7694} |
| `chromeRendererPssKb` | {'int': 7694} |
| `chromeRenderers` | {'int': 7694} |
| `chromeTabs` | {'int': 7694} |
| `chromeTabsProbedProfiles` | {'int': 7694} |
| `chromeUtilityPssKb` | {'int': 7694} |
| `desktopPssKb` | {'int': 7694} |
| `hostPssKb` | {'int': 7694} |
| `kind` | {'str': 7694} |
| `memAvailableKb` | {'int': 7694} |
| `memTotalKb` | {'int': 7694} |
| `otherPssKb` | {'int': 7694} |
| `processes` | {'int': 7694} |
| `pssFallbackProcesses` | {'int': 7694} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7694} |
| `boundedLogPssKb` | {'int': 7694} |
| `boxNodeOtherPssKb` | {'int': 7694} |
| `cookiePersistPssKb` | {'int': 7694} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7694} |
| `execDaemonWindowProcesses` | {'int': 7694} |
| `execDaemonWindowPssKb` | {'int': 7694} |
| `kind` | {'str': 7694} |
| `playwrightServerPssKb` | {'int': 7694} |
| `playwrightWorkerPssKb` | {'int': 7694} |
| `sandHostPssKb` | {'int': 7694} |
| `sessionSyncPssKb` | {'int': 7694} |
| `supervisorPssKb` | {'int': 7694} |
| `uaGovernorPssKb` | {'int': 7694} |
| `unrecognizedNodeProcesses` | {'int': 7694} |
| `unrecognizedNodePssKb` | {'int': 7694} |
| `webBotAuthPssKb` | {'int': 7694} |
| `windowRouterPssKb` | {'int': 7694} |
| `xfcePanelPssKb` | {'int': 7694} |
| `xvfbPssKb` | {'int': 7694} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1708} |
| `kind` | {'str': 1708} |
| `source` | {'str': 1708} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7694 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

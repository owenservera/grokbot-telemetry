# sandbox_telemetry_parse — 2026-12-17 05:33:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4406537 lines=9588
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4296 |
| `process_role_sample` | 4296 |
| `store_fuse_start` | 986 |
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
| `chromeBrowserPssKb` | {'int': 4296} |
| `chromeGpuPssKb` | {'int': 4296} |
| `chromeOtherPssKb` | {'int': 4296} |
| `chromeProcesses` | {'int': 4296} |
| `chromeProfiles` | {'int': 4296} |
| `chromeRendererMaxPssKb` | {'int': 4296} |
| `chromeRendererPssKb` | {'int': 4296} |
| `chromeRenderers` | {'int': 4296} |
| `chromeTabs` | {'int': 4296} |
| `chromeTabsProbedProfiles` | {'int': 4296} |
| `chromeUtilityPssKb` | {'int': 4296} |
| `desktopPssKb` | {'int': 4296} |
| `hostPssKb` | {'int': 4296} |
| `kind` | {'str': 4296} |
| `memAvailableKb` | {'int': 4296} |
| `memTotalKb` | {'int': 4296} |
| `otherPssKb` | {'int': 4296} |
| `processes` | {'int': 4296} |
| `pssFallbackProcesses` | {'int': 4296} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4296} |
| `boundedLogPssKb` | {'int': 4296} |
| `boxNodeOtherPssKb` | {'int': 4296} |
| `cookiePersistPssKb` | {'int': 4296} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4296} |
| `execDaemonWindowProcesses` | {'int': 4296} |
| `execDaemonWindowPssKb` | {'int': 4296} |
| `kind` | {'str': 4296} |
| `playwrightServerPssKb` | {'int': 4296} |
| `playwrightWorkerPssKb` | {'int': 4296} |
| `sandHostPssKb` | {'int': 4296} |
| `sessionSyncPssKb` | {'int': 4296} |
| `supervisorPssKb` | {'int': 4296} |
| `uaGovernorPssKb` | {'int': 4296} |
| `unrecognizedNodeProcesses` | {'int': 4296} |
| `unrecognizedNodePssKb` | {'int': 4296} |
| `webBotAuthPssKb` | {'int': 4296} |
| `windowRouterPssKb` | {'int': 4296} |
| `xfcePanelPssKb` | {'int': 4296} |
| `xvfbPssKb` | {'int': 4296} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 986} |
| `kind` | {'str': 986} |
| `source` | {'str': 986} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4296 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

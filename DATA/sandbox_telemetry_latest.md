# sandbox_telemetry_parse — 2026-12-15 07:04:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2352797 lines=5167
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2296 |
| `process_role_sample` | 2296 |
| `store_fuse_start` | 567 |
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
| `chromeBrowserPssKb` | {'int': 2296} |
| `chromeGpuPssKb` | {'int': 2296} |
| `chromeOtherPssKb` | {'int': 2296} |
| `chromeProcesses` | {'int': 2296} |
| `chromeProfiles` | {'int': 2296} |
| `chromeRendererMaxPssKb` | {'int': 2296} |
| `chromeRendererPssKb` | {'int': 2296} |
| `chromeRenderers` | {'int': 2296} |
| `chromeTabs` | {'int': 2296} |
| `chromeTabsProbedProfiles` | {'int': 2296} |
| `chromeUtilityPssKb` | {'int': 2296} |
| `desktopPssKb` | {'int': 2296} |
| `hostPssKb` | {'int': 2296} |
| `kind` | {'str': 2296} |
| `memAvailableKb` | {'int': 2296} |
| `memTotalKb` | {'int': 2296} |
| `otherPssKb` | {'int': 2296} |
| `processes` | {'int': 2296} |
| `pssFallbackProcesses` | {'int': 2296} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2296} |
| `boundedLogPssKb` | {'int': 2296} |
| `boxNodeOtherPssKb` | {'int': 2296} |
| `cookiePersistPssKb` | {'int': 2296} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2296} |
| `execDaemonWindowProcesses` | {'int': 2296} |
| `execDaemonWindowPssKb` | {'int': 2296} |
| `kind` | {'str': 2296} |
| `playwrightServerPssKb` | {'int': 2296} |
| `playwrightWorkerPssKb` | {'int': 2296} |
| `sandHostPssKb` | {'int': 2296} |
| `sessionSyncPssKb` | {'int': 2296} |
| `supervisorPssKb` | {'int': 2296} |
| `uaGovernorPssKb` | {'int': 2296} |
| `unrecognizedNodeProcesses` | {'int': 2296} |
| `unrecognizedNodePssKb` | {'int': 2296} |
| `webBotAuthPssKb` | {'int': 2296} |
| `windowRouterPssKb` | {'int': 2296} |
| `xfcePanelPssKb` | {'int': 2296} |
| `xvfbPssKb` | {'int': 2296} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 567} |
| `kind` | {'str': 567} |
| `source` | {'str': 567} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2296 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-15 07:02:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2350777 lines=5163
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2294 |
| `process_role_sample` | 2294 |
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
| `chromeBrowserPssKb` | {'int': 2294} |
| `chromeGpuPssKb` | {'int': 2294} |
| `chromeOtherPssKb` | {'int': 2294} |
| `chromeProcesses` | {'int': 2294} |
| `chromeProfiles` | {'int': 2294} |
| `chromeRendererMaxPssKb` | {'int': 2294} |
| `chromeRendererPssKb` | {'int': 2294} |
| `chromeRenderers` | {'int': 2294} |
| `chromeTabs` | {'int': 2294} |
| `chromeTabsProbedProfiles` | {'int': 2294} |
| `chromeUtilityPssKb` | {'int': 2294} |
| `desktopPssKb` | {'int': 2294} |
| `hostPssKb` | {'int': 2294} |
| `kind` | {'str': 2294} |
| `memAvailableKb` | {'int': 2294} |
| `memTotalKb` | {'int': 2294} |
| `otherPssKb` | {'int': 2294} |
| `processes` | {'int': 2294} |
| `pssFallbackProcesses` | {'int': 2294} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2294} |
| `boundedLogPssKb` | {'int': 2294} |
| `boxNodeOtherPssKb` | {'int': 2294} |
| `cookiePersistPssKb` | {'int': 2294} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2294} |
| `execDaemonWindowProcesses` | {'int': 2294} |
| `execDaemonWindowPssKb` | {'int': 2294} |
| `kind` | {'str': 2294} |
| `playwrightServerPssKb` | {'int': 2294} |
| `playwrightWorkerPssKb` | {'int': 2294} |
| `sandHostPssKb` | {'int': 2294} |
| `sessionSyncPssKb` | {'int': 2294} |
| `supervisorPssKb` | {'int': 2294} |
| `uaGovernorPssKb` | {'int': 2294} |
| `unrecognizedNodeProcesses` | {'int': 2294} |
| `unrecognizedNodePssKb` | {'int': 2294} |
| `webBotAuthPssKb` | {'int': 2294} |
| `windowRouterPssKb` | {'int': 2294} |
| `xfcePanelPssKb` | {'int': 2294} |
| `xvfbPssKb` | {'int': 2294} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 567} |
| `kind` | {'str': 567} |
| `source` | {'str': 567} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2294 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

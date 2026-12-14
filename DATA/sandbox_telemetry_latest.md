# sandbox_telemetry_parse — 2026-12-14 19:36:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1866067 lines=4114
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1822 |
| `process_role_sample` | 1822 |
| `store_fuse_start` | 462 |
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
| `chromeBrowserPssKb` | {'int': 1822} |
| `chromeGpuPssKb` | {'int': 1822} |
| `chromeOtherPssKb` | {'int': 1822} |
| `chromeProcesses` | {'int': 1822} |
| `chromeProfiles` | {'int': 1822} |
| `chromeRendererMaxPssKb` | {'int': 1822} |
| `chromeRendererPssKb` | {'int': 1822} |
| `chromeRenderers` | {'int': 1822} |
| `chromeTabs` | {'int': 1822} |
| `chromeTabsProbedProfiles` | {'int': 1822} |
| `chromeUtilityPssKb` | {'int': 1822} |
| `desktopPssKb` | {'int': 1822} |
| `hostPssKb` | {'int': 1822} |
| `kind` | {'str': 1822} |
| `memAvailableKb` | {'int': 1822} |
| `memTotalKb` | {'int': 1822} |
| `otherPssKb` | {'int': 1822} |
| `processes` | {'int': 1822} |
| `pssFallbackProcesses` | {'int': 1822} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1822} |
| `boundedLogPssKb` | {'int': 1822} |
| `boxNodeOtherPssKb` | {'int': 1822} |
| `cookiePersistPssKb` | {'int': 1822} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1822} |
| `execDaemonWindowProcesses` | {'int': 1822} |
| `execDaemonWindowPssKb` | {'int': 1822} |
| `kind` | {'str': 1822} |
| `playwrightServerPssKb` | {'int': 1822} |
| `playwrightWorkerPssKb` | {'int': 1822} |
| `sandHostPssKb` | {'int': 1822} |
| `sessionSyncPssKb` | {'int': 1822} |
| `supervisorPssKb` | {'int': 1822} |
| `uaGovernorPssKb` | {'int': 1822} |
| `unrecognizedNodeProcesses` | {'int': 1822} |
| `unrecognizedNodePssKb` | {'int': 1822} |
| `webBotAuthPssKb` | {'int': 1822} |
| `windowRouterPssKb` | {'int': 1822} |
| `xfcePanelPssKb` | {'int': 1822} |
| `xvfbPssKb` | {'int': 1822} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 462} |
| `kind` | {'str': 462} |
| `source` | {'str': 462} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1822 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

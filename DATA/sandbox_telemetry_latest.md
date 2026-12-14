# sandbox_telemetry_parse — 2026-12-14 20:23:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1897042 lines=4183
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1852 |
| `process_role_sample` | 1852 |
| `store_fuse_start` | 471 |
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
| `chromeBrowserPssKb` | {'int': 1852} |
| `chromeGpuPssKb` | {'int': 1852} |
| `chromeOtherPssKb` | {'int': 1852} |
| `chromeProcesses` | {'int': 1852} |
| `chromeProfiles` | {'int': 1852} |
| `chromeRendererMaxPssKb` | {'int': 1852} |
| `chromeRendererPssKb` | {'int': 1852} |
| `chromeRenderers` | {'int': 1852} |
| `chromeTabs` | {'int': 1852} |
| `chromeTabsProbedProfiles` | {'int': 1852} |
| `chromeUtilityPssKb` | {'int': 1852} |
| `desktopPssKb` | {'int': 1852} |
| `hostPssKb` | {'int': 1852} |
| `kind` | {'str': 1852} |
| `memAvailableKb` | {'int': 1852} |
| `memTotalKb` | {'int': 1852} |
| `otherPssKb` | {'int': 1852} |
| `processes` | {'int': 1852} |
| `pssFallbackProcesses` | {'int': 1852} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1852} |
| `boundedLogPssKb` | {'int': 1852} |
| `boxNodeOtherPssKb` | {'int': 1852} |
| `cookiePersistPssKb` | {'int': 1852} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1852} |
| `execDaemonWindowProcesses` | {'int': 1852} |
| `execDaemonWindowPssKb` | {'int': 1852} |
| `kind` | {'str': 1852} |
| `playwrightServerPssKb` | {'int': 1852} |
| `playwrightWorkerPssKb` | {'int': 1852} |
| `sandHostPssKb` | {'int': 1852} |
| `sessionSyncPssKb` | {'int': 1852} |
| `supervisorPssKb` | {'int': 1852} |
| `uaGovernorPssKb` | {'int': 1852} |
| `unrecognizedNodeProcesses` | {'int': 1852} |
| `unrecognizedNodePssKb` | {'int': 1852} |
| `webBotAuthPssKb` | {'int': 1852} |
| `windowRouterPssKb` | {'int': 1852} |
| `xfcePanelPssKb` | {'int': 1852} |
| `xvfbPssKb` | {'int': 1852} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 471} |
| `kind` | {'str': 471} |
| `source` | {'str': 471} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1852 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

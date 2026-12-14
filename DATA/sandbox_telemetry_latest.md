# sandbox_telemetry_parse — 2026-12-15 00:23:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2064102 lines=4541
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2015 |
| `process_role_sample` | 2015 |
| `store_fuse_start` | 503 |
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
| `chromeBrowserPssKb` | {'int': 2015} |
| `chromeGpuPssKb` | {'int': 2015} |
| `chromeOtherPssKb` | {'int': 2015} |
| `chromeProcesses` | {'int': 2015} |
| `chromeProfiles` | {'int': 2015} |
| `chromeRendererMaxPssKb` | {'int': 2015} |
| `chromeRendererPssKb` | {'int': 2015} |
| `chromeRenderers` | {'int': 2015} |
| `chromeTabs` | {'int': 2015} |
| `chromeTabsProbedProfiles` | {'int': 2015} |
| `chromeUtilityPssKb` | {'int': 2015} |
| `desktopPssKb` | {'int': 2015} |
| `hostPssKb` | {'int': 2015} |
| `kind` | {'str': 2015} |
| `memAvailableKb` | {'int': 2015} |
| `memTotalKb` | {'int': 2015} |
| `otherPssKb` | {'int': 2015} |
| `processes` | {'int': 2015} |
| `pssFallbackProcesses` | {'int': 2015} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2015} |
| `boundedLogPssKb` | {'int': 2015} |
| `boxNodeOtherPssKb` | {'int': 2015} |
| `cookiePersistPssKb` | {'int': 2015} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2015} |
| `execDaemonWindowProcesses` | {'int': 2015} |
| `execDaemonWindowPssKb` | {'int': 2015} |
| `kind` | {'str': 2015} |
| `playwrightServerPssKb` | {'int': 2015} |
| `playwrightWorkerPssKb` | {'int': 2015} |
| `sandHostPssKb` | {'int': 2015} |
| `sessionSyncPssKb` | {'int': 2015} |
| `supervisorPssKb` | {'int': 2015} |
| `uaGovernorPssKb` | {'int': 2015} |
| `unrecognizedNodeProcesses` | {'int': 2015} |
| `unrecognizedNodePssKb` | {'int': 2015} |
| `webBotAuthPssKb` | {'int': 2015} |
| `windowRouterPssKb` | {'int': 2015} |
| `xfcePanelPssKb` | {'int': 2015} |
| `xvfbPssKb` | {'int': 2015} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 503} |
| `kind` | {'str': 503} |
| `source` | {'str': 503} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2015 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

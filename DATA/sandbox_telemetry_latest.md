# sandbox_telemetry_parse — 2026-12-19 03:43:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6439561 lines=13970
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6282 |
| `process_role_sample` | 6282 |
| `store_fuse_start` | 1396 |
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
| `chromeBrowserPssKb` | {'int': 6282} |
| `chromeGpuPssKb` | {'int': 6282} |
| `chromeOtherPssKb` | {'int': 6282} |
| `chromeProcesses` | {'int': 6282} |
| `chromeProfiles` | {'int': 6282} |
| `chromeRendererMaxPssKb` | {'int': 6282} |
| `chromeRendererPssKb` | {'int': 6282} |
| `chromeRenderers` | {'int': 6282} |
| `chromeTabs` | {'int': 6282} |
| `chromeTabsProbedProfiles` | {'int': 6282} |
| `chromeUtilityPssKb` | {'int': 6282} |
| `desktopPssKb` | {'int': 6282} |
| `hostPssKb` | {'int': 6282} |
| `kind` | {'str': 6282} |
| `memAvailableKb` | {'int': 6282} |
| `memTotalKb` | {'int': 6282} |
| `otherPssKb` | {'int': 6282} |
| `processes` | {'int': 6282} |
| `pssFallbackProcesses` | {'int': 6282} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6282} |
| `boundedLogPssKb` | {'int': 6282} |
| `boxNodeOtherPssKb` | {'int': 6282} |
| `cookiePersistPssKb` | {'int': 6282} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6282} |
| `execDaemonWindowProcesses` | {'int': 6282} |
| `execDaemonWindowPssKb` | {'int': 6282} |
| `kind` | {'str': 6282} |
| `playwrightServerPssKb` | {'int': 6282} |
| `playwrightWorkerPssKb` | {'int': 6282} |
| `sandHostPssKb` | {'int': 6282} |
| `sessionSyncPssKb` | {'int': 6282} |
| `supervisorPssKb` | {'int': 6282} |
| `uaGovernorPssKb` | {'int': 6282} |
| `unrecognizedNodeProcesses` | {'int': 6282} |
| `unrecognizedNodePssKb` | {'int': 6282} |
| `webBotAuthPssKb` | {'int': 6282} |
| `windowRouterPssKb` | {'int': 6282} |
| `xfcePanelPssKb` | {'int': 6282} |
| `xvfbPssKb` | {'int': 6282} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1396} |
| `kind` | {'str': 1396} |
| `source` | {'str': 1396} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6282 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

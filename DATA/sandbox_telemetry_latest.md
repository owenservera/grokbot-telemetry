# sandbox_telemetry_parse — 2026-12-19 00:01:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6270363 lines=13608
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6116 |
| `process_role_sample` | 6116 |
| `store_fuse_start` | 1366 |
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
| `chromeBrowserPssKb` | {'int': 6116} |
| `chromeGpuPssKb` | {'int': 6116} |
| `chromeOtherPssKb` | {'int': 6116} |
| `chromeProcesses` | {'int': 6116} |
| `chromeProfiles` | {'int': 6116} |
| `chromeRendererMaxPssKb` | {'int': 6116} |
| `chromeRendererPssKb` | {'int': 6116} |
| `chromeRenderers` | {'int': 6116} |
| `chromeTabs` | {'int': 6116} |
| `chromeTabsProbedProfiles` | {'int': 6116} |
| `chromeUtilityPssKb` | {'int': 6116} |
| `desktopPssKb` | {'int': 6116} |
| `hostPssKb` | {'int': 6116} |
| `kind` | {'str': 6116} |
| `memAvailableKb` | {'int': 6116} |
| `memTotalKb` | {'int': 6116} |
| `otherPssKb` | {'int': 6116} |
| `processes` | {'int': 6116} |
| `pssFallbackProcesses` | {'int': 6116} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6116} |
| `boundedLogPssKb` | {'int': 6116} |
| `boxNodeOtherPssKb` | {'int': 6116} |
| `cookiePersistPssKb` | {'int': 6116} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6116} |
| `execDaemonWindowProcesses` | {'int': 6116} |
| `execDaemonWindowPssKb` | {'int': 6116} |
| `kind` | {'str': 6116} |
| `playwrightServerPssKb` | {'int': 6116} |
| `playwrightWorkerPssKb` | {'int': 6116} |
| `sandHostPssKb` | {'int': 6116} |
| `sessionSyncPssKb` | {'int': 6116} |
| `supervisorPssKb` | {'int': 6116} |
| `uaGovernorPssKb` | {'int': 6116} |
| `unrecognizedNodeProcesses` | {'int': 6116} |
| `unrecognizedNodePssKb` | {'int': 6116} |
| `webBotAuthPssKb` | {'int': 6116} |
| `windowRouterPssKb` | {'int': 6116} |
| `xfcePanelPssKb` | {'int': 6116} |
| `xvfbPssKb` | {'int': 6116} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1366} |
| `kind` | {'str': 1366} |
| `source` | {'str': 1366} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6116 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

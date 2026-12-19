# sandbox_telemetry_parse — 2026-12-19 04:42:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6474498 lines=14048
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6316 |
| `process_role_sample` | 6316 |
| `store_fuse_start` | 1406 |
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
| `chromeBrowserPssKb` | {'int': 6316} |
| `chromeGpuPssKb` | {'int': 6316} |
| `chromeOtherPssKb` | {'int': 6316} |
| `chromeProcesses` | {'int': 6316} |
| `chromeProfiles` | {'int': 6316} |
| `chromeRendererMaxPssKb` | {'int': 6316} |
| `chromeRendererPssKb` | {'int': 6316} |
| `chromeRenderers` | {'int': 6316} |
| `chromeTabs` | {'int': 6316} |
| `chromeTabsProbedProfiles` | {'int': 6316} |
| `chromeUtilityPssKb` | {'int': 6316} |
| `desktopPssKb` | {'int': 6316} |
| `hostPssKb` | {'int': 6316} |
| `kind` | {'str': 6316} |
| `memAvailableKb` | {'int': 6316} |
| `memTotalKb` | {'int': 6316} |
| `otherPssKb` | {'int': 6316} |
| `processes` | {'int': 6316} |
| `pssFallbackProcesses` | {'int': 6316} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6316} |
| `boundedLogPssKb` | {'int': 6316} |
| `boxNodeOtherPssKb` | {'int': 6316} |
| `cookiePersistPssKb` | {'int': 6316} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6316} |
| `execDaemonWindowProcesses` | {'int': 6316} |
| `execDaemonWindowPssKb` | {'int': 6316} |
| `kind` | {'str': 6316} |
| `playwrightServerPssKb` | {'int': 6316} |
| `playwrightWorkerPssKb` | {'int': 6316} |
| `sandHostPssKb` | {'int': 6316} |
| `sessionSyncPssKb` | {'int': 6316} |
| `supervisorPssKb` | {'int': 6316} |
| `uaGovernorPssKb` | {'int': 6316} |
| `unrecognizedNodeProcesses` | {'int': 6316} |
| `unrecognizedNodePssKb` | {'int': 6316} |
| `webBotAuthPssKb` | {'int': 6316} |
| `windowRouterPssKb` | {'int': 6316} |
| `xfcePanelPssKb` | {'int': 6316} |
| `xvfbPssKb` | {'int': 6316} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1406} |
| `kind` | {'str': 1406} |
| `source` | {'str': 1406} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6316 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-19 04:34:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6467459 lines=14034
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6309 |
| `process_role_sample` | 6309 |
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
| `chromeBrowserPssKb` | {'int': 6309} |
| `chromeGpuPssKb` | {'int': 6309} |
| `chromeOtherPssKb` | {'int': 6309} |
| `chromeProcesses` | {'int': 6309} |
| `chromeProfiles` | {'int': 6309} |
| `chromeRendererMaxPssKb` | {'int': 6309} |
| `chromeRendererPssKb` | {'int': 6309} |
| `chromeRenderers` | {'int': 6309} |
| `chromeTabs` | {'int': 6309} |
| `chromeTabsProbedProfiles` | {'int': 6309} |
| `chromeUtilityPssKb` | {'int': 6309} |
| `desktopPssKb` | {'int': 6309} |
| `hostPssKb` | {'int': 6309} |
| `kind` | {'str': 6309} |
| `memAvailableKb` | {'int': 6309} |
| `memTotalKb` | {'int': 6309} |
| `otherPssKb` | {'int': 6309} |
| `processes` | {'int': 6309} |
| `pssFallbackProcesses` | {'int': 6309} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6309} |
| `boundedLogPssKb` | {'int': 6309} |
| `boxNodeOtherPssKb` | {'int': 6309} |
| `cookiePersistPssKb` | {'int': 6309} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6309} |
| `execDaemonWindowProcesses` | {'int': 6309} |
| `execDaemonWindowPssKb` | {'int': 6309} |
| `kind` | {'str': 6309} |
| `playwrightServerPssKb` | {'int': 6309} |
| `playwrightWorkerPssKb` | {'int': 6309} |
| `sandHostPssKb` | {'int': 6309} |
| `sessionSyncPssKb` | {'int': 6309} |
| `supervisorPssKb` | {'int': 6309} |
| `uaGovernorPssKb` | {'int': 6309} |
| `unrecognizedNodeProcesses` | {'int': 6309} |
| `unrecognizedNodePssKb` | {'int': 6309} |
| `webBotAuthPssKb` | {'int': 6309} |
| `windowRouterPssKb` | {'int': 6309} |
| `xfcePanelPssKb` | {'int': 6309} |
| `xvfbPssKb` | {'int': 6309} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1406} |
| `kind` | {'str': 1406} |
| `source` | {'str': 1406} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6309 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

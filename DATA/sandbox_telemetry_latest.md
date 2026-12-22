# sandbox_telemetry_parse — 2026-12-22 03:44:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7200024 lines=15613
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7026 |
| `process_role_sample` | 7026 |
| `store_fuse_start` | 1549 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7026} |
| `chromeGpuPssKb` | {'int': 7026} |
| `chromeOtherPssKb` | {'int': 7026} |
| `chromeProcesses` | {'int': 7026} |
| `chromeProfiles` | {'int': 7026} |
| `chromeRendererMaxPssKb` | {'int': 7026} |
| `chromeRendererPssKb` | {'int': 7026} |
| `chromeRenderers` | {'int': 7026} |
| `chromeTabs` | {'int': 7026} |
| `chromeTabsProbedProfiles` | {'int': 7026} |
| `chromeUtilityPssKb` | {'int': 7026} |
| `desktopPssKb` | {'int': 7026} |
| `hostPssKb` | {'int': 7026} |
| `kind` | {'str': 7026} |
| `memAvailableKb` | {'int': 7026} |
| `memTotalKb` | {'int': 7026} |
| `otherPssKb` | {'int': 7026} |
| `processes` | {'int': 7026} |
| `pssFallbackProcesses` | {'int': 7026} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7026} |
| `boundedLogPssKb` | {'int': 7026} |
| `boxNodeOtherPssKb` | {'int': 7026} |
| `cookiePersistPssKb` | {'int': 7026} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7026} |
| `execDaemonWindowProcesses` | {'int': 7026} |
| `execDaemonWindowPssKb` | {'int': 7026} |
| `kind` | {'str': 7026} |
| `playwrightServerPssKb` | {'int': 7026} |
| `playwrightWorkerPssKb` | {'int': 7026} |
| `sandHostPssKb` | {'int': 7026} |
| `sessionSyncPssKb` | {'int': 7026} |
| `supervisorPssKb` | {'int': 7026} |
| `uaGovernorPssKb` | {'int': 7026} |
| `unrecognizedNodeProcesses` | {'int': 7026} |
| `unrecognizedNodePssKb` | {'int': 7026} |
| `webBotAuthPssKb` | {'int': 7026} |
| `windowRouterPssKb` | {'int': 7026} |
| `xfcePanelPssKb` | {'int': 7026} |
| `xvfbPssKb` | {'int': 7026} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1549} |
| `kind` | {'str': 1549} |
| `source` | {'str': 1549} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7026 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-18 19:30:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6081308 lines=13198
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5931 |
| `process_role_sample` | 5931 |
| `store_fuse_start` | 1326 |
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
| `chromeBrowserPssKb` | {'int': 5931} |
| `chromeGpuPssKb` | {'int': 5931} |
| `chromeOtherPssKb` | {'int': 5931} |
| `chromeProcesses` | {'int': 5931} |
| `chromeProfiles` | {'int': 5931} |
| `chromeRendererMaxPssKb` | {'int': 5931} |
| `chromeRendererPssKb` | {'int': 5931} |
| `chromeRenderers` | {'int': 5931} |
| `chromeTabs` | {'int': 5931} |
| `chromeTabsProbedProfiles` | {'int': 5931} |
| `chromeUtilityPssKb` | {'int': 5931} |
| `desktopPssKb` | {'int': 5931} |
| `hostPssKb` | {'int': 5931} |
| `kind` | {'str': 5931} |
| `memAvailableKb` | {'int': 5931} |
| `memTotalKb` | {'int': 5931} |
| `otherPssKb` | {'int': 5931} |
| `processes` | {'int': 5931} |
| `pssFallbackProcesses` | {'int': 5931} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5931} |
| `boundedLogPssKb` | {'int': 5931} |
| `boxNodeOtherPssKb` | {'int': 5931} |
| `cookiePersistPssKb` | {'int': 5931} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5931} |
| `execDaemonWindowProcesses` | {'int': 5931} |
| `execDaemonWindowPssKb` | {'int': 5931} |
| `kind` | {'str': 5931} |
| `playwrightServerPssKb` | {'int': 5931} |
| `playwrightWorkerPssKb` | {'int': 5931} |
| `sandHostPssKb` | {'int': 5931} |
| `sessionSyncPssKb` | {'int': 5931} |
| `supervisorPssKb` | {'int': 5931} |
| `uaGovernorPssKb` | {'int': 5931} |
| `unrecognizedNodeProcesses` | {'int': 5931} |
| `unrecognizedNodePssKb` | {'int': 5931} |
| `webBotAuthPssKb` | {'int': 5931} |
| `windowRouterPssKb` | {'int': 5931} |
| `xfcePanelPssKb` | {'int': 5931} |
| `xvfbPssKb` | {'int': 5931} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1326} |
| `kind` | {'str': 1326} |
| `source` | {'str': 1326} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5931 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

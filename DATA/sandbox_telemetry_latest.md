# sandbox_telemetry_parse — 2026-12-17 05:45:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4417669 lines=9610
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4307 |
| `process_role_sample` | 4307 |
| `store_fuse_start` | 986 |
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
| `chromeBrowserPssKb` | {'int': 4307} |
| `chromeGpuPssKb` | {'int': 4307} |
| `chromeOtherPssKb` | {'int': 4307} |
| `chromeProcesses` | {'int': 4307} |
| `chromeProfiles` | {'int': 4307} |
| `chromeRendererMaxPssKb` | {'int': 4307} |
| `chromeRendererPssKb` | {'int': 4307} |
| `chromeRenderers` | {'int': 4307} |
| `chromeTabs` | {'int': 4307} |
| `chromeTabsProbedProfiles` | {'int': 4307} |
| `chromeUtilityPssKb` | {'int': 4307} |
| `desktopPssKb` | {'int': 4307} |
| `hostPssKb` | {'int': 4307} |
| `kind` | {'str': 4307} |
| `memAvailableKb` | {'int': 4307} |
| `memTotalKb` | {'int': 4307} |
| `otherPssKb` | {'int': 4307} |
| `processes` | {'int': 4307} |
| `pssFallbackProcesses` | {'int': 4307} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4307} |
| `boundedLogPssKb` | {'int': 4307} |
| `boxNodeOtherPssKb` | {'int': 4307} |
| `cookiePersistPssKb` | {'int': 4307} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4307} |
| `execDaemonWindowProcesses` | {'int': 4307} |
| `execDaemonWindowPssKb` | {'int': 4307} |
| `kind` | {'str': 4307} |
| `playwrightServerPssKb` | {'int': 4307} |
| `playwrightWorkerPssKb` | {'int': 4307} |
| `sandHostPssKb` | {'int': 4307} |
| `sessionSyncPssKb` | {'int': 4307} |
| `supervisorPssKb` | {'int': 4307} |
| `uaGovernorPssKb` | {'int': 4307} |
| `unrecognizedNodeProcesses` | {'int': 4307} |
| `unrecognizedNodePssKb` | {'int': 4307} |
| `webBotAuthPssKb` | {'int': 4307} |
| `windowRouterPssKb` | {'int': 4307} |
| `xfcePanelPssKb` | {'int': 4307} |
| `xvfbPssKb` | {'int': 4307} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 986} |
| `kind` | {'str': 986} |
| `source` | {'str': 986} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4307 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

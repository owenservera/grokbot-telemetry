# sandbox_telemetry_parse — 2026-12-17 06:31:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4457561 lines=9694
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4346 |
| `process_role_sample` | 4346 |
| `store_fuse_start` | 992 |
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
| `chromeBrowserPssKb` | {'int': 4346} |
| `chromeGpuPssKb` | {'int': 4346} |
| `chromeOtherPssKb` | {'int': 4346} |
| `chromeProcesses` | {'int': 4346} |
| `chromeProfiles` | {'int': 4346} |
| `chromeRendererMaxPssKb` | {'int': 4346} |
| `chromeRendererPssKb` | {'int': 4346} |
| `chromeRenderers` | {'int': 4346} |
| `chromeTabs` | {'int': 4346} |
| `chromeTabsProbedProfiles` | {'int': 4346} |
| `chromeUtilityPssKb` | {'int': 4346} |
| `desktopPssKb` | {'int': 4346} |
| `hostPssKb` | {'int': 4346} |
| `kind` | {'str': 4346} |
| `memAvailableKb` | {'int': 4346} |
| `memTotalKb` | {'int': 4346} |
| `otherPssKb` | {'int': 4346} |
| `processes` | {'int': 4346} |
| `pssFallbackProcesses` | {'int': 4346} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4346} |
| `boundedLogPssKb` | {'int': 4346} |
| `boxNodeOtherPssKb` | {'int': 4346} |
| `cookiePersistPssKb` | {'int': 4346} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4346} |
| `execDaemonWindowProcesses` | {'int': 4346} |
| `execDaemonWindowPssKb` | {'int': 4346} |
| `kind` | {'str': 4346} |
| `playwrightServerPssKb` | {'int': 4346} |
| `playwrightWorkerPssKb` | {'int': 4346} |
| `sandHostPssKb` | {'int': 4346} |
| `sessionSyncPssKb` | {'int': 4346} |
| `supervisorPssKb` | {'int': 4346} |
| `uaGovernorPssKb` | {'int': 4346} |
| `unrecognizedNodeProcesses` | {'int': 4346} |
| `unrecognizedNodePssKb` | {'int': 4346} |
| `webBotAuthPssKb` | {'int': 4346} |
| `windowRouterPssKb` | {'int': 4346} |
| `xfcePanelPssKb` | {'int': 4346} |
| `xvfbPssKb` | {'int': 4346} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 992} |
| `kind` | {'str': 992} |
| `source` | {'str': 992} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4346 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

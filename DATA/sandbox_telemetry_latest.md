# sandbox_telemetry_parse — 2026-12-17 05:39:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4411597 lines=9598
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4301 |
| `process_role_sample` | 4301 |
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
| `chromeBrowserPssKb` | {'int': 4301} |
| `chromeGpuPssKb` | {'int': 4301} |
| `chromeOtherPssKb` | {'int': 4301} |
| `chromeProcesses` | {'int': 4301} |
| `chromeProfiles` | {'int': 4301} |
| `chromeRendererMaxPssKb` | {'int': 4301} |
| `chromeRendererPssKb` | {'int': 4301} |
| `chromeRenderers` | {'int': 4301} |
| `chromeTabs` | {'int': 4301} |
| `chromeTabsProbedProfiles` | {'int': 4301} |
| `chromeUtilityPssKb` | {'int': 4301} |
| `desktopPssKb` | {'int': 4301} |
| `hostPssKb` | {'int': 4301} |
| `kind` | {'str': 4301} |
| `memAvailableKb` | {'int': 4301} |
| `memTotalKb` | {'int': 4301} |
| `otherPssKb` | {'int': 4301} |
| `processes` | {'int': 4301} |
| `pssFallbackProcesses` | {'int': 4301} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4301} |
| `boundedLogPssKb` | {'int': 4301} |
| `boxNodeOtherPssKb` | {'int': 4301} |
| `cookiePersistPssKb` | {'int': 4301} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4301} |
| `execDaemonWindowProcesses` | {'int': 4301} |
| `execDaemonWindowPssKb` | {'int': 4301} |
| `kind` | {'str': 4301} |
| `playwrightServerPssKb` | {'int': 4301} |
| `playwrightWorkerPssKb` | {'int': 4301} |
| `sandHostPssKb` | {'int': 4301} |
| `sessionSyncPssKb` | {'int': 4301} |
| `supervisorPssKb` | {'int': 4301} |
| `uaGovernorPssKb` | {'int': 4301} |
| `unrecognizedNodeProcesses` | {'int': 4301} |
| `unrecognizedNodePssKb` | {'int': 4301} |
| `webBotAuthPssKb` | {'int': 4301} |
| `windowRouterPssKb` | {'int': 4301} |
| `xfcePanelPssKb` | {'int': 4301} |
| `xvfbPssKb` | {'int': 4301} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 986} |
| `kind` | {'str': 986} |
| `source` | {'str': 986} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4301 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

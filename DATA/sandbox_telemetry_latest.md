# sandbox_telemetry_parse — 2026-12-15 17:56:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2820930 lines=6189
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2751 |
| `process_role_sample` | 2751 |
| `store_fuse_start` | 677 |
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
| `chromeBrowserPssKb` | {'int': 2751} |
| `chromeGpuPssKb` | {'int': 2751} |
| `chromeOtherPssKb` | {'int': 2751} |
| `chromeProcesses` | {'int': 2751} |
| `chromeProfiles` | {'int': 2751} |
| `chromeRendererMaxPssKb` | {'int': 2751} |
| `chromeRendererPssKb` | {'int': 2751} |
| `chromeRenderers` | {'int': 2751} |
| `chromeTabs` | {'int': 2751} |
| `chromeTabsProbedProfiles` | {'int': 2751} |
| `chromeUtilityPssKb` | {'int': 2751} |
| `desktopPssKb` | {'int': 2751} |
| `hostPssKb` | {'int': 2751} |
| `kind` | {'str': 2751} |
| `memAvailableKb` | {'int': 2751} |
| `memTotalKb` | {'int': 2751} |
| `otherPssKb` | {'int': 2751} |
| `processes` | {'int': 2751} |
| `pssFallbackProcesses` | {'int': 2751} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2751} |
| `boundedLogPssKb` | {'int': 2751} |
| `boxNodeOtherPssKb` | {'int': 2751} |
| `cookiePersistPssKb` | {'int': 2751} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2751} |
| `execDaemonWindowProcesses` | {'int': 2751} |
| `execDaemonWindowPssKb` | {'int': 2751} |
| `kind` | {'str': 2751} |
| `playwrightServerPssKb` | {'int': 2751} |
| `playwrightWorkerPssKb` | {'int': 2751} |
| `sandHostPssKb` | {'int': 2751} |
| `sessionSyncPssKb` | {'int': 2751} |
| `supervisorPssKb` | {'int': 2751} |
| `uaGovernorPssKb` | {'int': 2751} |
| `unrecognizedNodeProcesses` | {'int': 2751} |
| `unrecognizedNodePssKb` | {'int': 2751} |
| `webBotAuthPssKb` | {'int': 2751} |
| `windowRouterPssKb` | {'int': 2751} |
| `xfcePanelPssKb` | {'int': 2751} |
| `xvfbPssKb` | {'int': 2751} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 677} |
| `kind` | {'str': 677} |
| `source` | {'str': 677} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2751 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

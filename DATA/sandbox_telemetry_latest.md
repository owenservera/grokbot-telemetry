# sandbox_telemetry_parse — 2026-12-16 05:58:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3339957 lines=7310
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3256 |
| `process_role_sample` | 3256 |
| `store_fuse_start` | 788 |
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
| `chromeBrowserPssKb` | {'int': 3256} |
| `chromeGpuPssKb` | {'int': 3256} |
| `chromeOtherPssKb` | {'int': 3256} |
| `chromeProcesses` | {'int': 3256} |
| `chromeProfiles` | {'int': 3256} |
| `chromeRendererMaxPssKb` | {'int': 3256} |
| `chromeRendererPssKb` | {'int': 3256} |
| `chromeRenderers` | {'int': 3256} |
| `chromeTabs` | {'int': 3256} |
| `chromeTabsProbedProfiles` | {'int': 3256} |
| `chromeUtilityPssKb` | {'int': 3256} |
| `desktopPssKb` | {'int': 3256} |
| `hostPssKb` | {'int': 3256} |
| `kind` | {'str': 3256} |
| `memAvailableKb` | {'int': 3256} |
| `memTotalKb` | {'int': 3256} |
| `otherPssKb` | {'int': 3256} |
| `processes` | {'int': 3256} |
| `pssFallbackProcesses` | {'int': 3256} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3256} |
| `boundedLogPssKb` | {'int': 3256} |
| `boxNodeOtherPssKb` | {'int': 3256} |
| `cookiePersistPssKb` | {'int': 3256} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3256} |
| `execDaemonWindowProcesses` | {'int': 3256} |
| `execDaemonWindowPssKb` | {'int': 3256} |
| `kind` | {'str': 3256} |
| `playwrightServerPssKb` | {'int': 3256} |
| `playwrightWorkerPssKb` | {'int': 3256} |
| `sandHostPssKb` | {'int': 3256} |
| `sessionSyncPssKb` | {'int': 3256} |
| `supervisorPssKb` | {'int': 3256} |
| `uaGovernorPssKb` | {'int': 3256} |
| `unrecognizedNodeProcesses` | {'int': 3256} |
| `unrecognizedNodePssKb` | {'int': 3256} |
| `webBotAuthPssKb` | {'int': 3256} |
| `windowRouterPssKb` | {'int': 3256} |
| `xfcePanelPssKb` | {'int': 3256} |
| `xvfbPssKb` | {'int': 3256} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 788} |
| `kind` | {'str': 788} |
| `source` | {'str': 788} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3256 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

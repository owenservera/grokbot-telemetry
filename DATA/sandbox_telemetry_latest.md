# sandbox_telemetry_parse — 2026-12-22 08:44:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7410359 lines=16073
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7231 |
| `process_role_sample` | 7231 |
| `store_fuse_start` | 1599 |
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
| `chromeBrowserPssKb` | {'int': 7231} |
| `chromeGpuPssKb` | {'int': 7231} |
| `chromeOtherPssKb` | {'int': 7231} |
| `chromeProcesses` | {'int': 7231} |
| `chromeProfiles` | {'int': 7231} |
| `chromeRendererMaxPssKb` | {'int': 7231} |
| `chromeRendererPssKb` | {'int': 7231} |
| `chromeRenderers` | {'int': 7231} |
| `chromeTabs` | {'int': 7231} |
| `chromeTabsProbedProfiles` | {'int': 7231} |
| `chromeUtilityPssKb` | {'int': 7231} |
| `desktopPssKb` | {'int': 7231} |
| `hostPssKb` | {'int': 7231} |
| `kind` | {'str': 7231} |
| `memAvailableKb` | {'int': 7231} |
| `memTotalKb` | {'int': 7231} |
| `otherPssKb` | {'int': 7231} |
| `processes` | {'int': 7231} |
| `pssFallbackProcesses` | {'int': 7231} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7231} |
| `boundedLogPssKb` | {'int': 7231} |
| `boxNodeOtherPssKb` | {'int': 7231} |
| `cookiePersistPssKb` | {'int': 7231} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7231} |
| `execDaemonWindowProcesses` | {'int': 7231} |
| `execDaemonWindowPssKb` | {'int': 7231} |
| `kind` | {'str': 7231} |
| `playwrightServerPssKb` | {'int': 7231} |
| `playwrightWorkerPssKb` | {'int': 7231} |
| `sandHostPssKb` | {'int': 7231} |
| `sessionSyncPssKb` | {'int': 7231} |
| `supervisorPssKb` | {'int': 7231} |
| `uaGovernorPssKb` | {'int': 7231} |
| `unrecognizedNodeProcesses` | {'int': 7231} |
| `unrecognizedNodePssKb` | {'int': 7231} |
| `webBotAuthPssKb` | {'int': 7231} |
| `windowRouterPssKb` | {'int': 7231} |
| `xfcePanelPssKb` | {'int': 7231} |
| `xvfbPssKb` | {'int': 7231} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1599} |
| `kind` | {'str': 1599} |
| `source` | {'str': 1599} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7231 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-17 23:42:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5238675 lines=11373
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5107 |
| `process_role_sample` | 5107 |
| `store_fuse_start` | 1149 |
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
| `chromeBrowserPssKb` | {'int': 5107} |
| `chromeGpuPssKb` | {'int': 5107} |
| `chromeOtherPssKb` | {'int': 5107} |
| `chromeProcesses` | {'int': 5107} |
| `chromeProfiles` | {'int': 5107} |
| `chromeRendererMaxPssKb` | {'int': 5107} |
| `chromeRendererPssKb` | {'int': 5107} |
| `chromeRenderers` | {'int': 5107} |
| `chromeTabs` | {'int': 5107} |
| `chromeTabsProbedProfiles` | {'int': 5107} |
| `chromeUtilityPssKb` | {'int': 5107} |
| `desktopPssKb` | {'int': 5107} |
| `hostPssKb` | {'int': 5107} |
| `kind` | {'str': 5107} |
| `memAvailableKb` | {'int': 5107} |
| `memTotalKb` | {'int': 5107} |
| `otherPssKb` | {'int': 5107} |
| `processes` | {'int': 5107} |
| `pssFallbackProcesses` | {'int': 5107} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5107} |
| `boundedLogPssKb` | {'int': 5107} |
| `boxNodeOtherPssKb` | {'int': 5107} |
| `cookiePersistPssKb` | {'int': 5107} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5107} |
| `execDaemonWindowProcesses` | {'int': 5107} |
| `execDaemonWindowPssKb` | {'int': 5107} |
| `kind` | {'str': 5107} |
| `playwrightServerPssKb` | {'int': 5107} |
| `playwrightWorkerPssKb` | {'int': 5107} |
| `sandHostPssKb` | {'int': 5107} |
| `sessionSyncPssKb` | {'int': 5107} |
| `supervisorPssKb` | {'int': 5107} |
| `uaGovernorPssKb` | {'int': 5107} |
| `unrecognizedNodeProcesses` | {'int': 5107} |
| `unrecognizedNodePssKb` | {'int': 5107} |
| `webBotAuthPssKb` | {'int': 5107} |
| `windowRouterPssKb` | {'int': 5107} |
| `xfcePanelPssKb` | {'int': 5107} |
| `xvfbPssKb` | {'int': 5107} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1149} |
| `kind` | {'str': 1149} |
| `source` | {'str': 1149} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5107 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

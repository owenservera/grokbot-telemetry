# sandbox_telemetry_parse — 2026-12-15 18:39:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2855768 lines=6263
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2785 |
| `process_role_sample` | 2785 |
| `store_fuse_start` | 683 |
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
| `chromeBrowserPssKb` | {'int': 2785} |
| `chromeGpuPssKb` | {'int': 2785} |
| `chromeOtherPssKb` | {'int': 2785} |
| `chromeProcesses` | {'int': 2785} |
| `chromeProfiles` | {'int': 2785} |
| `chromeRendererMaxPssKb` | {'int': 2785} |
| `chromeRendererPssKb` | {'int': 2785} |
| `chromeRenderers` | {'int': 2785} |
| `chromeTabs` | {'int': 2785} |
| `chromeTabsProbedProfiles` | {'int': 2785} |
| `chromeUtilityPssKb` | {'int': 2785} |
| `desktopPssKb` | {'int': 2785} |
| `hostPssKb` | {'int': 2785} |
| `kind` | {'str': 2785} |
| `memAvailableKb` | {'int': 2785} |
| `memTotalKb` | {'int': 2785} |
| `otherPssKb` | {'int': 2785} |
| `processes` | {'int': 2785} |
| `pssFallbackProcesses` | {'int': 2785} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2785} |
| `boundedLogPssKb` | {'int': 2785} |
| `boxNodeOtherPssKb` | {'int': 2785} |
| `cookiePersistPssKb` | {'int': 2785} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2785} |
| `execDaemonWindowProcesses` | {'int': 2785} |
| `execDaemonWindowPssKb` | {'int': 2785} |
| `kind` | {'str': 2785} |
| `playwrightServerPssKb` | {'int': 2785} |
| `playwrightWorkerPssKb` | {'int': 2785} |
| `sandHostPssKb` | {'int': 2785} |
| `sessionSyncPssKb` | {'int': 2785} |
| `supervisorPssKb` | {'int': 2785} |
| `uaGovernorPssKb` | {'int': 2785} |
| `unrecognizedNodeProcesses` | {'int': 2785} |
| `unrecognizedNodePssKb` | {'int': 2785} |
| `webBotAuthPssKb` | {'int': 2785} |
| `windowRouterPssKb` | {'int': 2785} |
| `xfcePanelPssKb` | {'int': 2785} |
| `xvfbPssKb` | {'int': 2785} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 683} |
| `kind` | {'str': 683} |
| `source` | {'str': 683} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2785 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

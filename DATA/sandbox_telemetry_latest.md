# sandbox_telemetry_parse — 2026-12-16 10:09:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3527500 lines=7709
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3439 |
| `process_role_sample` | 3439 |
| `store_fuse_start` | 821 |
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
| `chromeBrowserPssKb` | {'int': 3439} |
| `chromeGpuPssKb` | {'int': 3439} |
| `chromeOtherPssKb` | {'int': 3439} |
| `chromeProcesses` | {'int': 3439} |
| `chromeProfiles` | {'int': 3439} |
| `chromeRendererMaxPssKb` | {'int': 3439} |
| `chromeRendererPssKb` | {'int': 3439} |
| `chromeRenderers` | {'int': 3439} |
| `chromeTabs` | {'int': 3439} |
| `chromeTabsProbedProfiles` | {'int': 3439} |
| `chromeUtilityPssKb` | {'int': 3439} |
| `desktopPssKb` | {'int': 3439} |
| `hostPssKb` | {'int': 3439} |
| `kind` | {'str': 3439} |
| `memAvailableKb` | {'int': 3439} |
| `memTotalKb` | {'int': 3439} |
| `otherPssKb` | {'int': 3439} |
| `processes` | {'int': 3439} |
| `pssFallbackProcesses` | {'int': 3439} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3439} |
| `boundedLogPssKb` | {'int': 3439} |
| `boxNodeOtherPssKb` | {'int': 3439} |
| `cookiePersistPssKb` | {'int': 3439} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3439} |
| `execDaemonWindowProcesses` | {'int': 3439} |
| `execDaemonWindowPssKb` | {'int': 3439} |
| `kind` | {'str': 3439} |
| `playwrightServerPssKb` | {'int': 3439} |
| `playwrightWorkerPssKb` | {'int': 3439} |
| `sandHostPssKb` | {'int': 3439} |
| `sessionSyncPssKb` | {'int': 3439} |
| `supervisorPssKb` | {'int': 3439} |
| `uaGovernorPssKb` | {'int': 3439} |
| `unrecognizedNodeProcesses` | {'int': 3439} |
| `unrecognizedNodePssKb` | {'int': 3439} |
| `webBotAuthPssKb` | {'int': 3439} |
| `windowRouterPssKb` | {'int': 3439} |
| `xfcePanelPssKb` | {'int': 3439} |
| `xvfbPssKb` | {'int': 3439} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 821} |
| `kind` | {'str': 821} |
| `source` | {'str': 821} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3439 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

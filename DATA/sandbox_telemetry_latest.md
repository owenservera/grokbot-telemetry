# sandbox_telemetry_parse — 2026-12-16 09:48:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3507284 lines=7669
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3419 |
| `process_role_sample` | 3419 |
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
| `chromeBrowserPssKb` | {'int': 3419} |
| `chromeGpuPssKb` | {'int': 3419} |
| `chromeOtherPssKb` | {'int': 3419} |
| `chromeProcesses` | {'int': 3419} |
| `chromeProfiles` | {'int': 3419} |
| `chromeRendererMaxPssKb` | {'int': 3419} |
| `chromeRendererPssKb` | {'int': 3419} |
| `chromeRenderers` | {'int': 3419} |
| `chromeTabs` | {'int': 3419} |
| `chromeTabsProbedProfiles` | {'int': 3419} |
| `chromeUtilityPssKb` | {'int': 3419} |
| `desktopPssKb` | {'int': 3419} |
| `hostPssKb` | {'int': 3419} |
| `kind` | {'str': 3419} |
| `memAvailableKb` | {'int': 3419} |
| `memTotalKb` | {'int': 3419} |
| `otherPssKb` | {'int': 3419} |
| `processes` | {'int': 3419} |
| `pssFallbackProcesses` | {'int': 3419} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3419} |
| `boundedLogPssKb` | {'int': 3419} |
| `boxNodeOtherPssKb` | {'int': 3419} |
| `cookiePersistPssKb` | {'int': 3419} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3419} |
| `execDaemonWindowProcesses` | {'int': 3419} |
| `execDaemonWindowPssKb` | {'int': 3419} |
| `kind` | {'str': 3419} |
| `playwrightServerPssKb` | {'int': 3419} |
| `playwrightWorkerPssKb` | {'int': 3419} |
| `sandHostPssKb` | {'int': 3419} |
| `sessionSyncPssKb` | {'int': 3419} |
| `supervisorPssKb` | {'int': 3419} |
| `uaGovernorPssKb` | {'int': 3419} |
| `unrecognizedNodeProcesses` | {'int': 3419} |
| `unrecognizedNodePssKb` | {'int': 3419} |
| `webBotAuthPssKb` | {'int': 3419} |
| `windowRouterPssKb` | {'int': 3419} |
| `xfcePanelPssKb` | {'int': 3419} |
| `xvfbPssKb` | {'int': 3419} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 821} |
| `kind` | {'str': 821} |
| `source` | {'str': 821} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3419 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

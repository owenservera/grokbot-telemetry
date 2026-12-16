# sandbox_telemetry_parse — 2026-12-16 12:40:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3628275 lines=7927
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3537 |
| `process_role_sample` | 3537 |
| `store_fuse_start` | 843 |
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
| `chromeBrowserPssKb` | {'int': 3537} |
| `chromeGpuPssKb` | {'int': 3537} |
| `chromeOtherPssKb` | {'int': 3537} |
| `chromeProcesses` | {'int': 3537} |
| `chromeProfiles` | {'int': 3537} |
| `chromeRendererMaxPssKb` | {'int': 3537} |
| `chromeRendererPssKb` | {'int': 3537} |
| `chromeRenderers` | {'int': 3537} |
| `chromeTabs` | {'int': 3537} |
| `chromeTabsProbedProfiles` | {'int': 3537} |
| `chromeUtilityPssKb` | {'int': 3537} |
| `desktopPssKb` | {'int': 3537} |
| `hostPssKb` | {'int': 3537} |
| `kind` | {'str': 3537} |
| `memAvailableKb` | {'int': 3537} |
| `memTotalKb` | {'int': 3537} |
| `otherPssKb` | {'int': 3537} |
| `processes` | {'int': 3537} |
| `pssFallbackProcesses` | {'int': 3537} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3537} |
| `boundedLogPssKb` | {'int': 3537} |
| `boxNodeOtherPssKb` | {'int': 3537} |
| `cookiePersistPssKb` | {'int': 3537} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3537} |
| `execDaemonWindowProcesses` | {'int': 3537} |
| `execDaemonWindowPssKb` | {'int': 3537} |
| `kind` | {'str': 3537} |
| `playwrightServerPssKb` | {'int': 3537} |
| `playwrightWorkerPssKb` | {'int': 3537} |
| `sandHostPssKb` | {'int': 3537} |
| `sessionSyncPssKb` | {'int': 3537} |
| `supervisorPssKb` | {'int': 3537} |
| `uaGovernorPssKb` | {'int': 3537} |
| `unrecognizedNodeProcesses` | {'int': 3537} |
| `unrecognizedNodePssKb` | {'int': 3537} |
| `webBotAuthPssKb` | {'int': 3537} |
| `windowRouterPssKb` | {'int': 3537} |
| `xfcePanelPssKb` | {'int': 3537} |
| `xvfbPssKb` | {'int': 3537} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 843} |
| `kind` | {'str': 843} |
| `source` | {'str': 843} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3537 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

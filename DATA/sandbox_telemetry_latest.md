# sandbox_telemetry_parse — 2026-12-16 12:21:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3614974 lines=7899
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3524 |
| `process_role_sample` | 3524 |
| `store_fuse_start` | 841 |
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
| `chromeBrowserPssKb` | {'int': 3524} |
| `chromeGpuPssKb` | {'int': 3524} |
| `chromeOtherPssKb` | {'int': 3524} |
| `chromeProcesses` | {'int': 3524} |
| `chromeProfiles` | {'int': 3524} |
| `chromeRendererMaxPssKb` | {'int': 3524} |
| `chromeRendererPssKb` | {'int': 3524} |
| `chromeRenderers` | {'int': 3524} |
| `chromeTabs` | {'int': 3524} |
| `chromeTabsProbedProfiles` | {'int': 3524} |
| `chromeUtilityPssKb` | {'int': 3524} |
| `desktopPssKb` | {'int': 3524} |
| `hostPssKb` | {'int': 3524} |
| `kind` | {'str': 3524} |
| `memAvailableKb` | {'int': 3524} |
| `memTotalKb` | {'int': 3524} |
| `otherPssKb` | {'int': 3524} |
| `processes` | {'int': 3524} |
| `pssFallbackProcesses` | {'int': 3524} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3524} |
| `boundedLogPssKb` | {'int': 3524} |
| `boxNodeOtherPssKb` | {'int': 3524} |
| `cookiePersistPssKb` | {'int': 3524} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3524} |
| `execDaemonWindowProcesses` | {'int': 3524} |
| `execDaemonWindowPssKb` | {'int': 3524} |
| `kind` | {'str': 3524} |
| `playwrightServerPssKb` | {'int': 3524} |
| `playwrightWorkerPssKb` | {'int': 3524} |
| `sandHostPssKb` | {'int': 3524} |
| `sessionSyncPssKb` | {'int': 3524} |
| `supervisorPssKb` | {'int': 3524} |
| `uaGovernorPssKb` | {'int': 3524} |
| `unrecognizedNodeProcesses` | {'int': 3524} |
| `unrecognizedNodePssKb` | {'int': 3524} |
| `webBotAuthPssKb` | {'int': 3524} |
| `windowRouterPssKb` | {'int': 3524} |
| `xfcePanelPssKb` | {'int': 3524} |
| `xvfbPssKb` | {'int': 3524} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 841} |
| `kind` | {'str': 841} |
| `source` | {'str': 841} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3524 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

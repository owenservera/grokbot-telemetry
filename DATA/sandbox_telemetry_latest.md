# sandbox_telemetry_parse — 2026-12-15 13:52:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2646899 lines=5808
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2582 |
| `process_role_sample` | 2582 |
| `store_fuse_start` | 636 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2582} |
| `chromeGpuPssKb` | {'int': 2582} |
| `chromeOtherPssKb` | {'int': 2582} |
| `chromeProcesses` | {'int': 2582} |
| `chromeProfiles` | {'int': 2582} |
| `chromeRendererMaxPssKb` | {'int': 2582} |
| `chromeRendererPssKb` | {'int': 2582} |
| `chromeRenderers` | {'int': 2582} |
| `chromeTabs` | {'int': 2582} |
| `chromeTabsProbedProfiles` | {'int': 2582} |
| `chromeUtilityPssKb` | {'int': 2582} |
| `desktopPssKb` | {'int': 2582} |
| `hostPssKb` | {'int': 2582} |
| `kind` | {'str': 2582} |
| `memAvailableKb` | {'int': 2582} |
| `memTotalKb` | {'int': 2582} |
| `otherPssKb` | {'int': 2582} |
| `processes` | {'int': 2582} |
| `pssFallbackProcesses` | {'int': 2582} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2582} |
| `boundedLogPssKb` | {'int': 2582} |
| `boxNodeOtherPssKb` | {'int': 2582} |
| `cookiePersistPssKb` | {'int': 2582} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2582} |
| `execDaemonWindowProcesses` | {'int': 2582} |
| `execDaemonWindowPssKb` | {'int': 2582} |
| `kind` | {'str': 2582} |
| `playwrightServerPssKb` | {'int': 2582} |
| `playwrightWorkerPssKb` | {'int': 2582} |
| `sandHostPssKb` | {'int': 2582} |
| `sessionSyncPssKb` | {'int': 2582} |
| `supervisorPssKb` | {'int': 2582} |
| `uaGovernorPssKb` | {'int': 2582} |
| `unrecognizedNodeProcesses` | {'int': 2582} |
| `unrecognizedNodePssKb` | {'int': 2582} |
| `webBotAuthPssKb` | {'int': 2582} |
| `windowRouterPssKb` | {'int': 2582} |
| `xfcePanelPssKb` | {'int': 2582} |
| `xvfbPssKb` | {'int': 2582} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 636} |
| `kind` | {'str': 636} |
| `source` | {'str': 636} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2582 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-15 21:07:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2965386 lines=6496
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2892 |
| `process_role_sample` | 2892 |
| `store_fuse_start` | 702 |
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
| `chromeBrowserPssKb` | {'int': 2892} |
| `chromeGpuPssKb` | {'int': 2892} |
| `chromeOtherPssKb` | {'int': 2892} |
| `chromeProcesses` | {'int': 2892} |
| `chromeProfiles` | {'int': 2892} |
| `chromeRendererMaxPssKb` | {'int': 2892} |
| `chromeRendererPssKb` | {'int': 2892} |
| `chromeRenderers` | {'int': 2892} |
| `chromeTabs` | {'int': 2892} |
| `chromeTabsProbedProfiles` | {'int': 2892} |
| `chromeUtilityPssKb` | {'int': 2892} |
| `desktopPssKb` | {'int': 2892} |
| `hostPssKb` | {'int': 2892} |
| `kind` | {'str': 2892} |
| `memAvailableKb` | {'int': 2892} |
| `memTotalKb` | {'int': 2892} |
| `otherPssKb` | {'int': 2892} |
| `processes` | {'int': 2892} |
| `pssFallbackProcesses` | {'int': 2892} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2892} |
| `boundedLogPssKb` | {'int': 2892} |
| `boxNodeOtherPssKb` | {'int': 2892} |
| `cookiePersistPssKb` | {'int': 2892} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2892} |
| `execDaemonWindowProcesses` | {'int': 2892} |
| `execDaemonWindowPssKb` | {'int': 2892} |
| `kind` | {'str': 2892} |
| `playwrightServerPssKb` | {'int': 2892} |
| `playwrightWorkerPssKb` | {'int': 2892} |
| `sandHostPssKb` | {'int': 2892} |
| `sessionSyncPssKb` | {'int': 2892} |
| `supervisorPssKb` | {'int': 2892} |
| `uaGovernorPssKb` | {'int': 2892} |
| `unrecognizedNodeProcesses` | {'int': 2892} |
| `unrecognizedNodePssKb` | {'int': 2892} |
| `webBotAuthPssKb` | {'int': 2892} |
| `windowRouterPssKb` | {'int': 2892} |
| `xfcePanelPssKb` | {'int': 2892} |
| `xvfbPssKb` | {'int': 2892} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 702} |
| `kind` | {'str': 702} |
| `source` | {'str': 702} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2892 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

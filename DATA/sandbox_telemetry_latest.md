# sandbox_telemetry_parse — 2026-12-23 01:46:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8090971 lines=17558
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7892 |
| `process_role_sample` | 7892 |
| `store_fuse_start` | 1762 |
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
| `chromeBrowserPssKb` | {'int': 7892} |
| `chromeGpuPssKb` | {'int': 7892} |
| `chromeOtherPssKb` | {'int': 7892} |
| `chromeProcesses` | {'int': 7892} |
| `chromeProfiles` | {'int': 7892} |
| `chromeRendererMaxPssKb` | {'int': 7892} |
| `chromeRendererPssKb` | {'int': 7892} |
| `chromeRenderers` | {'int': 7892} |
| `chromeTabs` | {'int': 7892} |
| `chromeTabsProbedProfiles` | {'int': 7892} |
| `chromeUtilityPssKb` | {'int': 7892} |
| `desktopPssKb` | {'int': 7892} |
| `hostPssKb` | {'int': 7892} |
| `kind` | {'str': 7892} |
| `memAvailableKb` | {'int': 7892} |
| `memTotalKb` | {'int': 7892} |
| `otherPssKb` | {'int': 7892} |
| `processes` | {'int': 7892} |
| `pssFallbackProcesses` | {'int': 7892} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7892} |
| `boundedLogPssKb` | {'int': 7892} |
| `boxNodeOtherPssKb` | {'int': 7892} |
| `cookiePersistPssKb` | {'int': 7892} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7892} |
| `execDaemonWindowProcesses` | {'int': 7892} |
| `execDaemonWindowPssKb` | {'int': 7892} |
| `kind` | {'str': 7892} |
| `playwrightServerPssKb` | {'int': 7892} |
| `playwrightWorkerPssKb` | {'int': 7892} |
| `sandHostPssKb` | {'int': 7892} |
| `sessionSyncPssKb` | {'int': 7892} |
| `supervisorPssKb` | {'int': 7892} |
| `uaGovernorPssKb` | {'int': 7892} |
| `unrecognizedNodeProcesses` | {'int': 7892} |
| `unrecognizedNodePssKb` | {'int': 7892} |
| `webBotAuthPssKb` | {'int': 7892} |
| `windowRouterPssKb` | {'int': 7892} |
| `xfcePanelPssKb` | {'int': 7892} |
| `xvfbPssKb` | {'int': 7892} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1762} |
| `kind` | {'str': 1762} |
| `source` | {'str': 1762} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7892 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

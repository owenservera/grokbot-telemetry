# sandbox_telemetry_parse — 2026-12-22 00:24:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7062870 lines=15313
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6892 |
| `process_role_sample` | 6892 |
| `store_fuse_start` | 1517 |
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
| `chromeBrowserPssKb` | {'int': 6892} |
| `chromeGpuPssKb` | {'int': 6892} |
| `chromeOtherPssKb` | {'int': 6892} |
| `chromeProcesses` | {'int': 6892} |
| `chromeProfiles` | {'int': 6892} |
| `chromeRendererMaxPssKb` | {'int': 6892} |
| `chromeRendererPssKb` | {'int': 6892} |
| `chromeRenderers` | {'int': 6892} |
| `chromeTabs` | {'int': 6892} |
| `chromeTabsProbedProfiles` | {'int': 6892} |
| `chromeUtilityPssKb` | {'int': 6892} |
| `desktopPssKb` | {'int': 6892} |
| `hostPssKb` | {'int': 6892} |
| `kind` | {'str': 6892} |
| `memAvailableKb` | {'int': 6892} |
| `memTotalKb` | {'int': 6892} |
| `otherPssKb` | {'int': 6892} |
| `processes` | {'int': 6892} |
| `pssFallbackProcesses` | {'int': 6892} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6892} |
| `boundedLogPssKb` | {'int': 6892} |
| `boxNodeOtherPssKb` | {'int': 6892} |
| `cookiePersistPssKb` | {'int': 6892} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6892} |
| `execDaemonWindowProcesses` | {'int': 6892} |
| `execDaemonWindowPssKb` | {'int': 6892} |
| `kind` | {'str': 6892} |
| `playwrightServerPssKb` | {'int': 6892} |
| `playwrightWorkerPssKb` | {'int': 6892} |
| `sandHostPssKb` | {'int': 6892} |
| `sessionSyncPssKb` | {'int': 6892} |
| `supervisorPssKb` | {'int': 6892} |
| `uaGovernorPssKb` | {'int': 6892} |
| `unrecognizedNodeProcesses` | {'int': 6892} |
| `unrecognizedNodePssKb` | {'int': 6892} |
| `webBotAuthPssKb` | {'int': 6892} |
| `windowRouterPssKb` | {'int': 6892} |
| `xfcePanelPssKb` | {'int': 6892} |
| `xvfbPssKb` | {'int': 6892} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1517} |
| `kind` | {'str': 1517} |
| `source` | {'str': 1517} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6892 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

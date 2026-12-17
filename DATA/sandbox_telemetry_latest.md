# sandbox_telemetry_parse — 2026-12-17 11:24:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4685964 lines=10179
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4569 |
| `process_role_sample` | 4569 |
| `store_fuse_start` | 1031 |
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
| `chromeBrowserPssKb` | {'int': 4569} |
| `chromeGpuPssKb` | {'int': 4569} |
| `chromeOtherPssKb` | {'int': 4569} |
| `chromeProcesses` | {'int': 4569} |
| `chromeProfiles` | {'int': 4569} |
| `chromeRendererMaxPssKb` | {'int': 4569} |
| `chromeRendererPssKb` | {'int': 4569} |
| `chromeRenderers` | {'int': 4569} |
| `chromeTabs` | {'int': 4569} |
| `chromeTabsProbedProfiles` | {'int': 4569} |
| `chromeUtilityPssKb` | {'int': 4569} |
| `desktopPssKb` | {'int': 4569} |
| `hostPssKb` | {'int': 4569} |
| `kind` | {'str': 4569} |
| `memAvailableKb` | {'int': 4569} |
| `memTotalKb` | {'int': 4569} |
| `otherPssKb` | {'int': 4569} |
| `processes` | {'int': 4569} |
| `pssFallbackProcesses` | {'int': 4569} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4569} |
| `boundedLogPssKb` | {'int': 4569} |
| `boxNodeOtherPssKb` | {'int': 4569} |
| `cookiePersistPssKb` | {'int': 4569} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4569} |
| `execDaemonWindowProcesses` | {'int': 4569} |
| `execDaemonWindowPssKb` | {'int': 4569} |
| `kind` | {'str': 4569} |
| `playwrightServerPssKb` | {'int': 4569} |
| `playwrightWorkerPssKb` | {'int': 4569} |
| `sandHostPssKb` | {'int': 4569} |
| `sessionSyncPssKb` | {'int': 4569} |
| `supervisorPssKb` | {'int': 4569} |
| `uaGovernorPssKb` | {'int': 4569} |
| `unrecognizedNodeProcesses` | {'int': 4569} |
| `unrecognizedNodePssKb` | {'int': 4569} |
| `webBotAuthPssKb` | {'int': 4569} |
| `windowRouterPssKb` | {'int': 4569} |
| `xfcePanelPssKb` | {'int': 4569} |
| `xvfbPssKb` | {'int': 4569} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1031} |
| `kind` | {'str': 1031} |
| `source` | {'str': 1031} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4569 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

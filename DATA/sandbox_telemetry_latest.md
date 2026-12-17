# sandbox_telemetry_parse — 2026-12-17 05:36:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4409573 lines=9594
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4299 |
| `process_role_sample` | 4299 |
| `store_fuse_start` | 986 |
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
| `chromeBrowserPssKb` | {'int': 4299} |
| `chromeGpuPssKb` | {'int': 4299} |
| `chromeOtherPssKb` | {'int': 4299} |
| `chromeProcesses` | {'int': 4299} |
| `chromeProfiles` | {'int': 4299} |
| `chromeRendererMaxPssKb` | {'int': 4299} |
| `chromeRendererPssKb` | {'int': 4299} |
| `chromeRenderers` | {'int': 4299} |
| `chromeTabs` | {'int': 4299} |
| `chromeTabsProbedProfiles` | {'int': 4299} |
| `chromeUtilityPssKb` | {'int': 4299} |
| `desktopPssKb` | {'int': 4299} |
| `hostPssKb` | {'int': 4299} |
| `kind` | {'str': 4299} |
| `memAvailableKb` | {'int': 4299} |
| `memTotalKb` | {'int': 4299} |
| `otherPssKb` | {'int': 4299} |
| `processes` | {'int': 4299} |
| `pssFallbackProcesses` | {'int': 4299} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4299} |
| `boundedLogPssKb` | {'int': 4299} |
| `boxNodeOtherPssKb` | {'int': 4299} |
| `cookiePersistPssKb` | {'int': 4299} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4299} |
| `execDaemonWindowProcesses` | {'int': 4299} |
| `execDaemonWindowPssKb` | {'int': 4299} |
| `kind` | {'str': 4299} |
| `playwrightServerPssKb` | {'int': 4299} |
| `playwrightWorkerPssKb` | {'int': 4299} |
| `sandHostPssKb` | {'int': 4299} |
| `sessionSyncPssKb` | {'int': 4299} |
| `supervisorPssKb` | {'int': 4299} |
| `uaGovernorPssKb` | {'int': 4299} |
| `unrecognizedNodeProcesses` | {'int': 4299} |
| `unrecognizedNodePssKb` | {'int': 4299} |
| `webBotAuthPssKb` | {'int': 4299} |
| `windowRouterPssKb` | {'int': 4299} |
| `xfcePanelPssKb` | {'int': 4299} |
| `xvfbPssKb` | {'int': 4299} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 986} |
| `kind` | {'str': 986} |
| `source` | {'str': 986} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4299 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

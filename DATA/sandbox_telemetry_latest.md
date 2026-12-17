# sandbox_telemetry_parse — 2026-12-17 01:31:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4232512 lines=9208
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4127 |
| `process_role_sample` | 4127 |
| `store_fuse_start` | 944 |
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
| `chromeBrowserPssKb` | {'int': 4127} |
| `chromeGpuPssKb` | {'int': 4127} |
| `chromeOtherPssKb` | {'int': 4127} |
| `chromeProcesses` | {'int': 4127} |
| `chromeProfiles` | {'int': 4127} |
| `chromeRendererMaxPssKb` | {'int': 4127} |
| `chromeRendererPssKb` | {'int': 4127} |
| `chromeRenderers` | {'int': 4127} |
| `chromeTabs` | {'int': 4127} |
| `chromeTabsProbedProfiles` | {'int': 4127} |
| `chromeUtilityPssKb` | {'int': 4127} |
| `desktopPssKb` | {'int': 4127} |
| `hostPssKb` | {'int': 4127} |
| `kind` | {'str': 4127} |
| `memAvailableKb` | {'int': 4127} |
| `memTotalKb` | {'int': 4127} |
| `otherPssKb` | {'int': 4127} |
| `processes` | {'int': 4127} |
| `pssFallbackProcesses` | {'int': 4127} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4127} |
| `boundedLogPssKb` | {'int': 4127} |
| `boxNodeOtherPssKb` | {'int': 4127} |
| `cookiePersistPssKb` | {'int': 4127} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4127} |
| `execDaemonWindowProcesses` | {'int': 4127} |
| `execDaemonWindowPssKb` | {'int': 4127} |
| `kind` | {'str': 4127} |
| `playwrightServerPssKb` | {'int': 4127} |
| `playwrightWorkerPssKb` | {'int': 4127} |
| `sandHostPssKb` | {'int': 4127} |
| `sessionSyncPssKb` | {'int': 4127} |
| `supervisorPssKb` | {'int': 4127} |
| `uaGovernorPssKb` | {'int': 4127} |
| `unrecognizedNodeProcesses` | {'int': 4127} |
| `unrecognizedNodePssKb` | {'int': 4127} |
| `webBotAuthPssKb` | {'int': 4127} |
| `windowRouterPssKb` | {'int': 4127} |
| `xfcePanelPssKb` | {'int': 4127} |
| `xvfbPssKb` | {'int': 4127} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 944} |
| `kind` | {'str': 944} |
| `source` | {'str': 944} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4127 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

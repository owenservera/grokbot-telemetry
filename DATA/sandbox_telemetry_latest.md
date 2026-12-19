# sandbox_telemetry_parse — 2026-12-19 19:55:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6559470 lines=14234
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6399 |
| `process_role_sample` | 6399 |
| `store_fuse_start` | 1426 |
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
| `chromeBrowserPssKb` | {'int': 6399} |
| `chromeGpuPssKb` | {'int': 6399} |
| `chromeOtherPssKb` | {'int': 6399} |
| `chromeProcesses` | {'int': 6399} |
| `chromeProfiles` | {'int': 6399} |
| `chromeRendererMaxPssKb` | {'int': 6399} |
| `chromeRendererPssKb` | {'int': 6399} |
| `chromeRenderers` | {'int': 6399} |
| `chromeTabs` | {'int': 6399} |
| `chromeTabsProbedProfiles` | {'int': 6399} |
| `chromeUtilityPssKb` | {'int': 6399} |
| `desktopPssKb` | {'int': 6399} |
| `hostPssKb` | {'int': 6399} |
| `kind` | {'str': 6399} |
| `memAvailableKb` | {'int': 6399} |
| `memTotalKb` | {'int': 6399} |
| `otherPssKb` | {'int': 6399} |
| `processes` | {'int': 6399} |
| `pssFallbackProcesses` | {'int': 6399} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6399} |
| `boundedLogPssKb` | {'int': 6399} |
| `boxNodeOtherPssKb` | {'int': 6399} |
| `cookiePersistPssKb` | {'int': 6399} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6399} |
| `execDaemonWindowProcesses` | {'int': 6399} |
| `execDaemonWindowPssKb` | {'int': 6399} |
| `kind` | {'str': 6399} |
| `playwrightServerPssKb` | {'int': 6399} |
| `playwrightWorkerPssKb` | {'int': 6399} |
| `sandHostPssKb` | {'int': 6399} |
| `sessionSyncPssKb` | {'int': 6399} |
| `supervisorPssKb` | {'int': 6399} |
| `uaGovernorPssKb` | {'int': 6399} |
| `unrecognizedNodeProcesses` | {'int': 6399} |
| `unrecognizedNodePssKb` | {'int': 6399} |
| `webBotAuthPssKb` | {'int': 6399} |
| `windowRouterPssKb` | {'int': 6399} |
| `xfcePanelPssKb` | {'int': 6399} |
| `xvfbPssKb` | {'int': 6399} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1426} |
| `kind` | {'str': 1426} |
| `source` | {'str': 1426} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6399 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

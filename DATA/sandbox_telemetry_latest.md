# sandbox_telemetry_parse — 2026-12-17 15:31:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4876066 lines=10590
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4754 |
| `process_role_sample` | 4754 |
| `store_fuse_start` | 1072 |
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
| `chromeBrowserPssKb` | {'int': 4754} |
| `chromeGpuPssKb` | {'int': 4754} |
| `chromeOtherPssKb` | {'int': 4754} |
| `chromeProcesses` | {'int': 4754} |
| `chromeProfiles` | {'int': 4754} |
| `chromeRendererMaxPssKb` | {'int': 4754} |
| `chromeRendererPssKb` | {'int': 4754} |
| `chromeRenderers` | {'int': 4754} |
| `chromeTabs` | {'int': 4754} |
| `chromeTabsProbedProfiles` | {'int': 4754} |
| `chromeUtilityPssKb` | {'int': 4754} |
| `desktopPssKb` | {'int': 4754} |
| `hostPssKb` | {'int': 4754} |
| `kind` | {'str': 4754} |
| `memAvailableKb` | {'int': 4754} |
| `memTotalKb` | {'int': 4754} |
| `otherPssKb` | {'int': 4754} |
| `processes` | {'int': 4754} |
| `pssFallbackProcesses` | {'int': 4754} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4754} |
| `boundedLogPssKb` | {'int': 4754} |
| `boxNodeOtherPssKb` | {'int': 4754} |
| `cookiePersistPssKb` | {'int': 4754} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4754} |
| `execDaemonWindowProcesses` | {'int': 4754} |
| `execDaemonWindowPssKb` | {'int': 4754} |
| `kind` | {'str': 4754} |
| `playwrightServerPssKb` | {'int': 4754} |
| `playwrightWorkerPssKb` | {'int': 4754} |
| `sandHostPssKb` | {'int': 4754} |
| `sessionSyncPssKb` | {'int': 4754} |
| `supervisorPssKb` | {'int': 4754} |
| `uaGovernorPssKb` | {'int': 4754} |
| `unrecognizedNodeProcesses` | {'int': 4754} |
| `unrecognizedNodePssKb` | {'int': 4754} |
| `webBotAuthPssKb` | {'int': 4754} |
| `windowRouterPssKb` | {'int': 4754} |
| `xfcePanelPssKb` | {'int': 4754} |
| `xvfbPssKb` | {'int': 4754} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1072} |
| `kind` | {'str': 1072} |
| `source` | {'str': 1072} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4754 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

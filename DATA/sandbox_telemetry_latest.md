# sandbox_telemetry_parse — 2026-12-17 02:57:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4291270 lines=9337
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4184 |
| `process_role_sample` | 4184 |
| `store_fuse_start` | 959 |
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
| `chromeBrowserPssKb` | {'int': 4184} |
| `chromeGpuPssKb` | {'int': 4184} |
| `chromeOtherPssKb` | {'int': 4184} |
| `chromeProcesses` | {'int': 4184} |
| `chromeProfiles` | {'int': 4184} |
| `chromeRendererMaxPssKb` | {'int': 4184} |
| `chromeRendererPssKb` | {'int': 4184} |
| `chromeRenderers` | {'int': 4184} |
| `chromeTabs` | {'int': 4184} |
| `chromeTabsProbedProfiles` | {'int': 4184} |
| `chromeUtilityPssKb` | {'int': 4184} |
| `desktopPssKb` | {'int': 4184} |
| `hostPssKb` | {'int': 4184} |
| `kind` | {'str': 4184} |
| `memAvailableKb` | {'int': 4184} |
| `memTotalKb` | {'int': 4184} |
| `otherPssKb` | {'int': 4184} |
| `processes` | {'int': 4184} |
| `pssFallbackProcesses` | {'int': 4184} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4184} |
| `boundedLogPssKb` | {'int': 4184} |
| `boxNodeOtherPssKb` | {'int': 4184} |
| `cookiePersistPssKb` | {'int': 4184} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4184} |
| `execDaemonWindowProcesses` | {'int': 4184} |
| `execDaemonWindowPssKb` | {'int': 4184} |
| `kind` | {'str': 4184} |
| `playwrightServerPssKb` | {'int': 4184} |
| `playwrightWorkerPssKb` | {'int': 4184} |
| `sandHostPssKb` | {'int': 4184} |
| `sessionSyncPssKb` | {'int': 4184} |
| `supervisorPssKb` | {'int': 4184} |
| `uaGovernorPssKb` | {'int': 4184} |
| `unrecognizedNodeProcesses` | {'int': 4184} |
| `unrecognizedNodePssKb` | {'int': 4184} |
| `webBotAuthPssKb` | {'int': 4184} |
| `windowRouterPssKb` | {'int': 4184} |
| `xfcePanelPssKb` | {'int': 4184} |
| `xvfbPssKb` | {'int': 4184} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 959} |
| `kind` | {'str': 959} |
| `source` | {'str': 959} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4184 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

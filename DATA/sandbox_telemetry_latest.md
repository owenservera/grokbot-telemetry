# sandbox_telemetry_parse — 2026-12-17 11:43:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4703241 lines=10214
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4586 |
| `process_role_sample` | 4586 |
| `store_fuse_start` | 1032 |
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
| `chromeBrowserPssKb` | {'int': 4586} |
| `chromeGpuPssKb` | {'int': 4586} |
| `chromeOtherPssKb` | {'int': 4586} |
| `chromeProcesses` | {'int': 4586} |
| `chromeProfiles` | {'int': 4586} |
| `chromeRendererMaxPssKb` | {'int': 4586} |
| `chromeRendererPssKb` | {'int': 4586} |
| `chromeRenderers` | {'int': 4586} |
| `chromeTabs` | {'int': 4586} |
| `chromeTabsProbedProfiles` | {'int': 4586} |
| `chromeUtilityPssKb` | {'int': 4586} |
| `desktopPssKb` | {'int': 4586} |
| `hostPssKb` | {'int': 4586} |
| `kind` | {'str': 4586} |
| `memAvailableKb` | {'int': 4586} |
| `memTotalKb` | {'int': 4586} |
| `otherPssKb` | {'int': 4586} |
| `processes` | {'int': 4586} |
| `pssFallbackProcesses` | {'int': 4586} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4586} |
| `boundedLogPssKb` | {'int': 4586} |
| `boxNodeOtherPssKb` | {'int': 4586} |
| `cookiePersistPssKb` | {'int': 4586} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4586} |
| `execDaemonWindowProcesses` | {'int': 4586} |
| `execDaemonWindowPssKb` | {'int': 4586} |
| `kind` | {'str': 4586} |
| `playwrightServerPssKb` | {'int': 4586} |
| `playwrightWorkerPssKb` | {'int': 4586} |
| `sandHostPssKb` | {'int': 4586} |
| `sessionSyncPssKb` | {'int': 4586} |
| `supervisorPssKb` | {'int': 4586} |
| `uaGovernorPssKb` | {'int': 4586} |
| `unrecognizedNodeProcesses` | {'int': 4586} |
| `unrecognizedNodePssKb` | {'int': 4586} |
| `webBotAuthPssKb` | {'int': 4586} |
| `windowRouterPssKb` | {'int': 4586} |
| `xfcePanelPssKb` | {'int': 4586} |
| `xvfbPssKb` | {'int': 4586} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1032} |
| `kind` | {'str': 1032} |
| `source` | {'str': 1032} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4586 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

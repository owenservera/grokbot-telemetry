# sandbox_telemetry_parse — 2026-12-18 08:15:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5614508 lines=12180
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5475 |
| `process_role_sample` | 5475 |
| `store_fuse_start` | 1220 |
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
| `chromeBrowserPssKb` | {'int': 5475} |
| `chromeGpuPssKb` | {'int': 5475} |
| `chromeOtherPssKb` | {'int': 5475} |
| `chromeProcesses` | {'int': 5475} |
| `chromeProfiles` | {'int': 5475} |
| `chromeRendererMaxPssKb` | {'int': 5475} |
| `chromeRendererPssKb` | {'int': 5475} |
| `chromeRenderers` | {'int': 5475} |
| `chromeTabs` | {'int': 5475} |
| `chromeTabsProbedProfiles` | {'int': 5475} |
| `chromeUtilityPssKb` | {'int': 5475} |
| `desktopPssKb` | {'int': 5475} |
| `hostPssKb` | {'int': 5475} |
| `kind` | {'str': 5475} |
| `memAvailableKb` | {'int': 5475} |
| `memTotalKb` | {'int': 5475} |
| `otherPssKb` | {'int': 5475} |
| `processes` | {'int': 5475} |
| `pssFallbackProcesses` | {'int': 5475} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5475} |
| `boundedLogPssKb` | {'int': 5475} |
| `boxNodeOtherPssKb` | {'int': 5475} |
| `cookiePersistPssKb` | {'int': 5475} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5475} |
| `execDaemonWindowProcesses` | {'int': 5475} |
| `execDaemonWindowPssKb` | {'int': 5475} |
| `kind` | {'str': 5475} |
| `playwrightServerPssKb` | {'int': 5475} |
| `playwrightWorkerPssKb` | {'int': 5475} |
| `sandHostPssKb` | {'int': 5475} |
| `sessionSyncPssKb` | {'int': 5475} |
| `supervisorPssKb` | {'int': 5475} |
| `uaGovernorPssKb` | {'int': 5475} |
| `unrecognizedNodeProcesses` | {'int': 5475} |
| `unrecognizedNodePssKb` | {'int': 5475} |
| `webBotAuthPssKb` | {'int': 5475} |
| `windowRouterPssKb` | {'int': 5475} |
| `xfcePanelPssKb` | {'int': 5475} |
| `xvfbPssKb` | {'int': 5475} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1220} |
| `kind` | {'str': 1220} |
| `source` | {'str': 1220} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5475 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

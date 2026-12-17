# sandbox_telemetry_parse — 2026-12-17 13:00:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4763924 lines=10346
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4645 |
| `process_role_sample` | 4645 |
| `store_fuse_start` | 1046 |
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
| `chromeBrowserPssKb` | {'int': 4645} |
| `chromeGpuPssKb` | {'int': 4645} |
| `chromeOtherPssKb` | {'int': 4645} |
| `chromeProcesses` | {'int': 4645} |
| `chromeProfiles` | {'int': 4645} |
| `chromeRendererMaxPssKb` | {'int': 4645} |
| `chromeRendererPssKb` | {'int': 4645} |
| `chromeRenderers` | {'int': 4645} |
| `chromeTabs` | {'int': 4645} |
| `chromeTabsProbedProfiles` | {'int': 4645} |
| `chromeUtilityPssKb` | {'int': 4645} |
| `desktopPssKb` | {'int': 4645} |
| `hostPssKb` | {'int': 4645} |
| `kind` | {'str': 4645} |
| `memAvailableKb` | {'int': 4645} |
| `memTotalKb` | {'int': 4645} |
| `otherPssKb` | {'int': 4645} |
| `processes` | {'int': 4645} |
| `pssFallbackProcesses` | {'int': 4645} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4645} |
| `boundedLogPssKb` | {'int': 4645} |
| `boxNodeOtherPssKb` | {'int': 4645} |
| `cookiePersistPssKb` | {'int': 4645} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4645} |
| `execDaemonWindowProcesses` | {'int': 4645} |
| `execDaemonWindowPssKb` | {'int': 4645} |
| `kind` | {'str': 4645} |
| `playwrightServerPssKb` | {'int': 4645} |
| `playwrightWorkerPssKb` | {'int': 4645} |
| `sandHostPssKb` | {'int': 4645} |
| `sessionSyncPssKb` | {'int': 4645} |
| `supervisorPssKb` | {'int': 4645} |
| `uaGovernorPssKb` | {'int': 4645} |
| `unrecognizedNodeProcesses` | {'int': 4645} |
| `unrecognizedNodePssKb` | {'int': 4645} |
| `webBotAuthPssKb` | {'int': 4645} |
| `windowRouterPssKb` | {'int': 4645} |
| `xfcePanelPssKb` | {'int': 4645} |
| `xvfbPssKb` | {'int': 4645} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1046} |
| `kind` | {'str': 1046} |
| `source` | {'str': 1046} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4645 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

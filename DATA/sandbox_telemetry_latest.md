# sandbox_telemetry_parse — 2026-12-21 14:53:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6643543 lines=14414
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6481 |
| `process_role_sample` | 6481 |
| `store_fuse_start` | 1440 |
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
| `chromeBrowserPssKb` | {'int': 6481} |
| `chromeGpuPssKb` | {'int': 6481} |
| `chromeOtherPssKb` | {'int': 6481} |
| `chromeProcesses` | {'int': 6481} |
| `chromeProfiles` | {'int': 6481} |
| `chromeRendererMaxPssKb` | {'int': 6481} |
| `chromeRendererPssKb` | {'int': 6481} |
| `chromeRenderers` | {'int': 6481} |
| `chromeTabs` | {'int': 6481} |
| `chromeTabsProbedProfiles` | {'int': 6481} |
| `chromeUtilityPssKb` | {'int': 6481} |
| `desktopPssKb` | {'int': 6481} |
| `hostPssKb` | {'int': 6481} |
| `kind` | {'str': 6481} |
| `memAvailableKb` | {'int': 6481} |
| `memTotalKb` | {'int': 6481} |
| `otherPssKb` | {'int': 6481} |
| `processes` | {'int': 6481} |
| `pssFallbackProcesses` | {'int': 6481} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6481} |
| `boundedLogPssKb` | {'int': 6481} |
| `boxNodeOtherPssKb` | {'int': 6481} |
| `cookiePersistPssKb` | {'int': 6481} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6481} |
| `execDaemonWindowProcesses` | {'int': 6481} |
| `execDaemonWindowPssKb` | {'int': 6481} |
| `kind` | {'str': 6481} |
| `playwrightServerPssKb` | {'int': 6481} |
| `playwrightWorkerPssKb` | {'int': 6481} |
| `sandHostPssKb` | {'int': 6481} |
| `sessionSyncPssKb` | {'int': 6481} |
| `supervisorPssKb` | {'int': 6481} |
| `uaGovernorPssKb` | {'int': 6481} |
| `unrecognizedNodeProcesses` | {'int': 6481} |
| `unrecognizedNodePssKb` | {'int': 6481} |
| `webBotAuthPssKb` | {'int': 6481} |
| `windowRouterPssKb` | {'int': 6481} |
| `xfcePanelPssKb` | {'int': 6481} |
| `xvfbPssKb` | {'int': 6481} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1440} |
| `kind` | {'str': 1440} |
| `source` | {'str': 1440} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6481 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

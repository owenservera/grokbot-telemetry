# sandbox_telemetry_parse — 2026-12-18 12:25:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5798209 lines=12574
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5655 |
| `process_role_sample` | 5655 |
| `store_fuse_start` | 1254 |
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
| `chromeBrowserPssKb` | {'int': 5655} |
| `chromeGpuPssKb` | {'int': 5655} |
| `chromeOtherPssKb` | {'int': 5655} |
| `chromeProcesses` | {'int': 5655} |
| `chromeProfiles` | {'int': 5655} |
| `chromeRendererMaxPssKb` | {'int': 5655} |
| `chromeRendererPssKb` | {'int': 5655} |
| `chromeRenderers` | {'int': 5655} |
| `chromeTabs` | {'int': 5655} |
| `chromeTabsProbedProfiles` | {'int': 5655} |
| `chromeUtilityPssKb` | {'int': 5655} |
| `desktopPssKb` | {'int': 5655} |
| `hostPssKb` | {'int': 5655} |
| `kind` | {'str': 5655} |
| `memAvailableKb` | {'int': 5655} |
| `memTotalKb` | {'int': 5655} |
| `otherPssKb` | {'int': 5655} |
| `processes` | {'int': 5655} |
| `pssFallbackProcesses` | {'int': 5655} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5655} |
| `boundedLogPssKb` | {'int': 5655} |
| `boxNodeOtherPssKb` | {'int': 5655} |
| `cookiePersistPssKb` | {'int': 5655} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5655} |
| `execDaemonWindowProcesses` | {'int': 5655} |
| `execDaemonWindowPssKb` | {'int': 5655} |
| `kind` | {'str': 5655} |
| `playwrightServerPssKb` | {'int': 5655} |
| `playwrightWorkerPssKb` | {'int': 5655} |
| `sandHostPssKb` | {'int': 5655} |
| `sessionSyncPssKb` | {'int': 5655} |
| `supervisorPssKb` | {'int': 5655} |
| `uaGovernorPssKb` | {'int': 5655} |
| `unrecognizedNodeProcesses` | {'int': 5655} |
| `unrecognizedNodePssKb` | {'int': 5655} |
| `webBotAuthPssKb` | {'int': 5655} |
| `windowRouterPssKb` | {'int': 5655} |
| `xfcePanelPssKb` | {'int': 5655} |
| `xvfbPssKb` | {'int': 5655} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1254} |
| `kind` | {'str': 1254} |
| `source` | {'str': 1254} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5655 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

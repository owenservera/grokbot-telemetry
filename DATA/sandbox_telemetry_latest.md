# sandbox_telemetry_parse — 2026-12-17 23:26:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5225384 lines=11345
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5094 |
| `process_role_sample` | 5094 |
| `store_fuse_start` | 1147 |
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
| `chromeBrowserPssKb` | {'int': 5094} |
| `chromeGpuPssKb` | {'int': 5094} |
| `chromeOtherPssKb` | {'int': 5094} |
| `chromeProcesses` | {'int': 5094} |
| `chromeProfiles` | {'int': 5094} |
| `chromeRendererMaxPssKb` | {'int': 5094} |
| `chromeRendererPssKb` | {'int': 5094} |
| `chromeRenderers` | {'int': 5094} |
| `chromeTabs` | {'int': 5094} |
| `chromeTabsProbedProfiles` | {'int': 5094} |
| `chromeUtilityPssKb` | {'int': 5094} |
| `desktopPssKb` | {'int': 5094} |
| `hostPssKb` | {'int': 5094} |
| `kind` | {'str': 5094} |
| `memAvailableKb` | {'int': 5094} |
| `memTotalKb` | {'int': 5094} |
| `otherPssKb` | {'int': 5094} |
| `processes` | {'int': 5094} |
| `pssFallbackProcesses` | {'int': 5094} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5094} |
| `boundedLogPssKb` | {'int': 5094} |
| `boxNodeOtherPssKb` | {'int': 5094} |
| `cookiePersistPssKb` | {'int': 5094} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5094} |
| `execDaemonWindowProcesses` | {'int': 5094} |
| `execDaemonWindowPssKb` | {'int': 5094} |
| `kind` | {'str': 5094} |
| `playwrightServerPssKb` | {'int': 5094} |
| `playwrightWorkerPssKb` | {'int': 5094} |
| `sandHostPssKb` | {'int': 5094} |
| `sessionSyncPssKb` | {'int': 5094} |
| `supervisorPssKb` | {'int': 5094} |
| `uaGovernorPssKb` | {'int': 5094} |
| `unrecognizedNodeProcesses` | {'int': 5094} |
| `unrecognizedNodePssKb` | {'int': 5094} |
| `webBotAuthPssKb` | {'int': 5094} |
| `windowRouterPssKb` | {'int': 5094} |
| `xfcePanelPssKb` | {'int': 5094} |
| `xvfbPssKb` | {'int': 5094} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1147} |
| `kind` | {'str': 1147} |
| `source` | {'str': 1147} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5094 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

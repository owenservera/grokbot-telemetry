# sandbox_telemetry_parse — 2026-12-19 01:08:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6315433 lines=13707
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6160 |
| `process_role_sample` | 6160 |
| `store_fuse_start` | 1377 |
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
| `chromeBrowserPssKb` | {'int': 6160} |
| `chromeGpuPssKb` | {'int': 6160} |
| `chromeOtherPssKb` | {'int': 6160} |
| `chromeProcesses` | {'int': 6160} |
| `chromeProfiles` | {'int': 6160} |
| `chromeRendererMaxPssKb` | {'int': 6160} |
| `chromeRendererPssKb` | {'int': 6160} |
| `chromeRenderers` | {'int': 6160} |
| `chromeTabs` | {'int': 6160} |
| `chromeTabsProbedProfiles` | {'int': 6160} |
| `chromeUtilityPssKb` | {'int': 6160} |
| `desktopPssKb` | {'int': 6160} |
| `hostPssKb` | {'int': 6160} |
| `kind` | {'str': 6160} |
| `memAvailableKb` | {'int': 6160} |
| `memTotalKb` | {'int': 6160} |
| `otherPssKb` | {'int': 6160} |
| `processes` | {'int': 6160} |
| `pssFallbackProcesses` | {'int': 6160} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6160} |
| `boundedLogPssKb` | {'int': 6160} |
| `boxNodeOtherPssKb` | {'int': 6160} |
| `cookiePersistPssKb` | {'int': 6160} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6160} |
| `execDaemonWindowProcesses` | {'int': 6160} |
| `execDaemonWindowPssKb` | {'int': 6160} |
| `kind` | {'str': 6160} |
| `playwrightServerPssKb` | {'int': 6160} |
| `playwrightWorkerPssKb` | {'int': 6160} |
| `sandHostPssKb` | {'int': 6160} |
| `sessionSyncPssKb` | {'int': 6160} |
| `supervisorPssKb` | {'int': 6160} |
| `uaGovernorPssKb` | {'int': 6160} |
| `unrecognizedNodeProcesses` | {'int': 6160} |
| `unrecognizedNodePssKb` | {'int': 6160} |
| `webBotAuthPssKb` | {'int': 6160} |
| `windowRouterPssKb` | {'int': 6160} |
| `xfcePanelPssKb` | {'int': 6160} |
| `xvfbPssKb` | {'int': 6160} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1377} |
| `kind` | {'str': 1377} |
| `source` | {'str': 1377} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6160 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

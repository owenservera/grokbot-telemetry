# sandbox_telemetry_parse — 2026-12-19 01:23:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6328585 lines=13734
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6173 |
| `process_role_sample` | 6173 |
| `store_fuse_start` | 1378 |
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
| `chromeBrowserPssKb` | {'int': 6173} |
| `chromeGpuPssKb` | {'int': 6173} |
| `chromeOtherPssKb` | {'int': 6173} |
| `chromeProcesses` | {'int': 6173} |
| `chromeProfiles` | {'int': 6173} |
| `chromeRendererMaxPssKb` | {'int': 6173} |
| `chromeRendererPssKb` | {'int': 6173} |
| `chromeRenderers` | {'int': 6173} |
| `chromeTabs` | {'int': 6173} |
| `chromeTabsProbedProfiles` | {'int': 6173} |
| `chromeUtilityPssKb` | {'int': 6173} |
| `desktopPssKb` | {'int': 6173} |
| `hostPssKb` | {'int': 6173} |
| `kind` | {'str': 6173} |
| `memAvailableKb` | {'int': 6173} |
| `memTotalKb` | {'int': 6173} |
| `otherPssKb` | {'int': 6173} |
| `processes` | {'int': 6173} |
| `pssFallbackProcesses` | {'int': 6173} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6173} |
| `boundedLogPssKb` | {'int': 6173} |
| `boxNodeOtherPssKb` | {'int': 6173} |
| `cookiePersistPssKb` | {'int': 6173} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6173} |
| `execDaemonWindowProcesses` | {'int': 6173} |
| `execDaemonWindowPssKb` | {'int': 6173} |
| `kind` | {'str': 6173} |
| `playwrightServerPssKb` | {'int': 6173} |
| `playwrightWorkerPssKb` | {'int': 6173} |
| `sandHostPssKb` | {'int': 6173} |
| `sessionSyncPssKb` | {'int': 6173} |
| `supervisorPssKb` | {'int': 6173} |
| `uaGovernorPssKb` | {'int': 6173} |
| `unrecognizedNodeProcesses` | {'int': 6173} |
| `unrecognizedNodePssKb` | {'int': 6173} |
| `webBotAuthPssKb` | {'int': 6173} |
| `windowRouterPssKb` | {'int': 6173} |
| `xfcePanelPssKb` | {'int': 6173} |
| `xvfbPssKb` | {'int': 6173} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1378} |
| `kind` | {'str': 1378} |
| `source` | {'str': 1378} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6173 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

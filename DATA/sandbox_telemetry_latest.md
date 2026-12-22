# sandbox_telemetry_parse — 2026-12-22 06:47:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7331871 lines=15899
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7155 |
| `process_role_sample` | 7155 |
| `store_fuse_start` | 1577 |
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
| `chromeBrowserPssKb` | {'int': 7155} |
| `chromeGpuPssKb` | {'int': 7155} |
| `chromeOtherPssKb` | {'int': 7155} |
| `chromeProcesses` | {'int': 7155} |
| `chromeProfiles` | {'int': 7155} |
| `chromeRendererMaxPssKb` | {'int': 7155} |
| `chromeRendererPssKb` | {'int': 7155} |
| `chromeRenderers` | {'int': 7155} |
| `chromeTabs` | {'int': 7155} |
| `chromeTabsProbedProfiles` | {'int': 7155} |
| `chromeUtilityPssKb` | {'int': 7155} |
| `desktopPssKb` | {'int': 7155} |
| `hostPssKb` | {'int': 7155} |
| `kind` | {'str': 7155} |
| `memAvailableKb` | {'int': 7155} |
| `memTotalKb` | {'int': 7155} |
| `otherPssKb` | {'int': 7155} |
| `processes` | {'int': 7155} |
| `pssFallbackProcesses` | {'int': 7155} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7155} |
| `boundedLogPssKb` | {'int': 7155} |
| `boxNodeOtherPssKb` | {'int': 7155} |
| `cookiePersistPssKb` | {'int': 7155} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7155} |
| `execDaemonWindowProcesses` | {'int': 7155} |
| `execDaemonWindowPssKb` | {'int': 7155} |
| `kind` | {'str': 7155} |
| `playwrightServerPssKb` | {'int': 7155} |
| `playwrightWorkerPssKb` | {'int': 7155} |
| `sandHostPssKb` | {'int': 7155} |
| `sessionSyncPssKb` | {'int': 7155} |
| `supervisorPssKb` | {'int': 7155} |
| `uaGovernorPssKb` | {'int': 7155} |
| `unrecognizedNodeProcesses` | {'int': 7155} |
| `unrecognizedNodePssKb` | {'int': 7155} |
| `webBotAuthPssKb` | {'int': 7155} |
| `windowRouterPssKb` | {'int': 7155} |
| `xfcePanelPssKb` | {'int': 7155} |
| `xvfbPssKb` | {'int': 7155} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1577} |
| `kind` | {'str': 1577} |
| `source` | {'str': 1577} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7155 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

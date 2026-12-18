# sandbox_telemetry_parse — 2026-12-18 01:01:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5291855 lines=11485
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5159 |
| `process_role_sample` | 5159 |
| `store_fuse_start` | 1157 |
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
| `chromeBrowserPssKb` | {'int': 5159} |
| `chromeGpuPssKb` | {'int': 5159} |
| `chromeOtherPssKb` | {'int': 5159} |
| `chromeProcesses` | {'int': 5159} |
| `chromeProfiles` | {'int': 5159} |
| `chromeRendererMaxPssKb` | {'int': 5159} |
| `chromeRendererPssKb` | {'int': 5159} |
| `chromeRenderers` | {'int': 5159} |
| `chromeTabs` | {'int': 5159} |
| `chromeTabsProbedProfiles` | {'int': 5159} |
| `chromeUtilityPssKb` | {'int': 5159} |
| `desktopPssKb` | {'int': 5159} |
| `hostPssKb` | {'int': 5159} |
| `kind` | {'str': 5159} |
| `memAvailableKb` | {'int': 5159} |
| `memTotalKb` | {'int': 5159} |
| `otherPssKb` | {'int': 5159} |
| `processes` | {'int': 5159} |
| `pssFallbackProcesses` | {'int': 5159} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5159} |
| `boundedLogPssKb` | {'int': 5159} |
| `boxNodeOtherPssKb` | {'int': 5159} |
| `cookiePersistPssKb` | {'int': 5159} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5159} |
| `execDaemonWindowProcesses` | {'int': 5159} |
| `execDaemonWindowPssKb` | {'int': 5159} |
| `kind` | {'str': 5159} |
| `playwrightServerPssKb` | {'int': 5159} |
| `playwrightWorkerPssKb` | {'int': 5159} |
| `sandHostPssKb` | {'int': 5159} |
| `sessionSyncPssKb` | {'int': 5159} |
| `supervisorPssKb` | {'int': 5159} |
| `uaGovernorPssKb` | {'int': 5159} |
| `unrecognizedNodeProcesses` | {'int': 5159} |
| `unrecognizedNodePssKb` | {'int': 5159} |
| `webBotAuthPssKb` | {'int': 5159} |
| `windowRouterPssKb` | {'int': 5159} |
| `xfcePanelPssKb` | {'int': 5159} |
| `xvfbPssKb` | {'int': 5159} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1157} |
| `kind` | {'str': 1157} |
| `source` | {'str': 1157} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5159 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

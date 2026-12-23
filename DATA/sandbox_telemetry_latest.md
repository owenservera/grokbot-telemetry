# sandbox_telemetry_parse — 2026-12-23 08:00:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8379164 lines=18162
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8174 |
| `process_role_sample` | 8174 |
| `store_fuse_start` | 1802 |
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
| `chromeBrowserPssKb` | {'int': 8174} |
| `chromeGpuPssKb` | {'int': 8174} |
| `chromeOtherPssKb` | {'int': 8174} |
| `chromeProcesses` | {'int': 8174} |
| `chromeProfiles` | {'int': 8174} |
| `chromeRendererMaxPssKb` | {'int': 8174} |
| `chromeRendererPssKb` | {'int': 8174} |
| `chromeRenderers` | {'int': 8174} |
| `chromeTabs` | {'int': 8174} |
| `chromeTabsProbedProfiles` | {'int': 8174} |
| `chromeUtilityPssKb` | {'int': 8174} |
| `desktopPssKb` | {'int': 8174} |
| `hostPssKb` | {'int': 8174} |
| `kind` | {'str': 8174} |
| `memAvailableKb` | {'int': 8174} |
| `memTotalKb` | {'int': 8174} |
| `otherPssKb` | {'int': 8174} |
| `processes` | {'int': 8174} |
| `pssFallbackProcesses` | {'int': 8174} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8174} |
| `boundedLogPssKb` | {'int': 8174} |
| `boxNodeOtherPssKb` | {'int': 8174} |
| `cookiePersistPssKb` | {'int': 8174} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8174} |
| `execDaemonWindowProcesses` | {'int': 8174} |
| `execDaemonWindowPssKb` | {'int': 8174} |
| `kind` | {'str': 8174} |
| `playwrightServerPssKb` | {'int': 8174} |
| `playwrightWorkerPssKb` | {'int': 8174} |
| `sandHostPssKb` | {'int': 8174} |
| `sessionSyncPssKb` | {'int': 8174} |
| `supervisorPssKb` | {'int': 8174} |
| `uaGovernorPssKb` | {'int': 8174} |
| `unrecognizedNodeProcesses` | {'int': 8174} |
| `unrecognizedNodePssKb` | {'int': 8174} |
| `webBotAuthPssKb` | {'int': 8174} |
| `windowRouterPssKb` | {'int': 8174} |
| `xfcePanelPssKb` | {'int': 8174} |
| `xvfbPssKb` | {'int': 8174} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1802} |
| `kind` | {'str': 1802} |
| `source` | {'str': 1802} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8174 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

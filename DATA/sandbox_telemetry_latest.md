# sandbox_telemetry_parse — 2026-12-17 16:58:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4944657 lines=10735
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4821 |
| `process_role_sample` | 4821 |
| `store_fuse_start` | 1083 |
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
| `chromeBrowserPssKb` | {'int': 4821} |
| `chromeGpuPssKb` | {'int': 4821} |
| `chromeOtherPssKb` | {'int': 4821} |
| `chromeProcesses` | {'int': 4821} |
| `chromeProfiles` | {'int': 4821} |
| `chromeRendererMaxPssKb` | {'int': 4821} |
| `chromeRendererPssKb` | {'int': 4821} |
| `chromeRenderers` | {'int': 4821} |
| `chromeTabs` | {'int': 4821} |
| `chromeTabsProbedProfiles` | {'int': 4821} |
| `chromeUtilityPssKb` | {'int': 4821} |
| `desktopPssKb` | {'int': 4821} |
| `hostPssKb` | {'int': 4821} |
| `kind` | {'str': 4821} |
| `memAvailableKb` | {'int': 4821} |
| `memTotalKb` | {'int': 4821} |
| `otherPssKb` | {'int': 4821} |
| `processes` | {'int': 4821} |
| `pssFallbackProcesses` | {'int': 4821} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4821} |
| `boundedLogPssKb` | {'int': 4821} |
| `boxNodeOtherPssKb` | {'int': 4821} |
| `cookiePersistPssKb` | {'int': 4821} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4821} |
| `execDaemonWindowProcesses` | {'int': 4821} |
| `execDaemonWindowPssKb` | {'int': 4821} |
| `kind` | {'str': 4821} |
| `playwrightServerPssKb` | {'int': 4821} |
| `playwrightWorkerPssKb` | {'int': 4821} |
| `sandHostPssKb` | {'int': 4821} |
| `sessionSyncPssKb` | {'int': 4821} |
| `supervisorPssKb` | {'int': 4821} |
| `uaGovernorPssKb` | {'int': 4821} |
| `unrecognizedNodeProcesses` | {'int': 4821} |
| `unrecognizedNodePssKb` | {'int': 4821} |
| `webBotAuthPssKb` | {'int': 4821} |
| `windowRouterPssKb` | {'int': 4821} |
| `xfcePanelPssKb` | {'int': 4821} |
| `xvfbPssKb` | {'int': 4821} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1083} |
| `kind` | {'str': 1083} |
| `source` | {'str': 1083} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4821 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

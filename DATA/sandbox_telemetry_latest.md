# sandbox_telemetry_parse — 2026-12-22 07:50:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7372122 lines=15988
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7194 |
| `process_role_sample` | 7194 |
| `store_fuse_start` | 1588 |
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
| `chromeBrowserPssKb` | {'int': 7194} |
| `chromeGpuPssKb` | {'int': 7194} |
| `chromeOtherPssKb` | {'int': 7194} |
| `chromeProcesses` | {'int': 7194} |
| `chromeProfiles` | {'int': 7194} |
| `chromeRendererMaxPssKb` | {'int': 7194} |
| `chromeRendererPssKb` | {'int': 7194} |
| `chromeRenderers` | {'int': 7194} |
| `chromeTabs` | {'int': 7194} |
| `chromeTabsProbedProfiles` | {'int': 7194} |
| `chromeUtilityPssKb` | {'int': 7194} |
| `desktopPssKb` | {'int': 7194} |
| `hostPssKb` | {'int': 7194} |
| `kind` | {'str': 7194} |
| `memAvailableKb` | {'int': 7194} |
| `memTotalKb` | {'int': 7194} |
| `otherPssKb` | {'int': 7194} |
| `processes` | {'int': 7194} |
| `pssFallbackProcesses` | {'int': 7194} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7194} |
| `boundedLogPssKb` | {'int': 7194} |
| `boxNodeOtherPssKb` | {'int': 7194} |
| `cookiePersistPssKb` | {'int': 7194} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7194} |
| `execDaemonWindowProcesses` | {'int': 7194} |
| `execDaemonWindowPssKb` | {'int': 7194} |
| `kind` | {'str': 7194} |
| `playwrightServerPssKb` | {'int': 7194} |
| `playwrightWorkerPssKb` | {'int': 7194} |
| `sandHostPssKb` | {'int': 7194} |
| `sessionSyncPssKb` | {'int': 7194} |
| `supervisorPssKb` | {'int': 7194} |
| `uaGovernorPssKb` | {'int': 7194} |
| `unrecognizedNodeProcesses` | {'int': 7194} |
| `unrecognizedNodePssKb` | {'int': 7194} |
| `webBotAuthPssKb` | {'int': 7194} |
| `windowRouterPssKb` | {'int': 7194} |
| `xfcePanelPssKb` | {'int': 7194} |
| `xvfbPssKb` | {'int': 7194} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1588} |
| `kind` | {'str': 1588} |
| `source` | {'str': 1588} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7194 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

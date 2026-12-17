# sandbox_telemetry_parse — 2026-12-17 12:31:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4740374 lines=10296
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4622 |
| `process_role_sample` | 4622 |
| `store_fuse_start` | 1042 |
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
| `chromeBrowserPssKb` | {'int': 4622} |
| `chromeGpuPssKb` | {'int': 4622} |
| `chromeOtherPssKb` | {'int': 4622} |
| `chromeProcesses` | {'int': 4622} |
| `chromeProfiles` | {'int': 4622} |
| `chromeRendererMaxPssKb` | {'int': 4622} |
| `chromeRendererPssKb` | {'int': 4622} |
| `chromeRenderers` | {'int': 4622} |
| `chromeTabs` | {'int': 4622} |
| `chromeTabsProbedProfiles` | {'int': 4622} |
| `chromeUtilityPssKb` | {'int': 4622} |
| `desktopPssKb` | {'int': 4622} |
| `hostPssKb` | {'int': 4622} |
| `kind` | {'str': 4622} |
| `memAvailableKb` | {'int': 4622} |
| `memTotalKb` | {'int': 4622} |
| `otherPssKb` | {'int': 4622} |
| `processes` | {'int': 4622} |
| `pssFallbackProcesses` | {'int': 4622} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4622} |
| `boundedLogPssKb` | {'int': 4622} |
| `boxNodeOtherPssKb` | {'int': 4622} |
| `cookiePersistPssKb` | {'int': 4622} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4622} |
| `execDaemonWindowProcesses` | {'int': 4622} |
| `execDaemonWindowPssKb` | {'int': 4622} |
| `kind` | {'str': 4622} |
| `playwrightServerPssKb` | {'int': 4622} |
| `playwrightWorkerPssKb` | {'int': 4622} |
| `sandHostPssKb` | {'int': 4622} |
| `sessionSyncPssKb` | {'int': 4622} |
| `supervisorPssKb` | {'int': 4622} |
| `uaGovernorPssKb` | {'int': 4622} |
| `unrecognizedNodeProcesses` | {'int': 4622} |
| `unrecognizedNodePssKb` | {'int': 4622} |
| `webBotAuthPssKb` | {'int': 4622} |
| `windowRouterPssKb` | {'int': 4622} |
| `xfcePanelPssKb` | {'int': 4622} |
| `xvfbPssKb` | {'int': 4622} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1042} |
| `kind` | {'str': 1042} |
| `source` | {'str': 1042} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4622 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

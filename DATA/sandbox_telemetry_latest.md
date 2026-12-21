# sandbox_telemetry_parse — 2026-12-21 16:02:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6690601 lines=14516
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6527 |
| `process_role_sample` | 6527 |
| `store_fuse_start` | 1450 |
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
| `chromeBrowserPssKb` | {'int': 6527} |
| `chromeGpuPssKb` | {'int': 6527} |
| `chromeOtherPssKb` | {'int': 6527} |
| `chromeProcesses` | {'int': 6527} |
| `chromeProfiles` | {'int': 6527} |
| `chromeRendererMaxPssKb` | {'int': 6527} |
| `chromeRendererPssKb` | {'int': 6527} |
| `chromeRenderers` | {'int': 6527} |
| `chromeTabs` | {'int': 6527} |
| `chromeTabsProbedProfiles` | {'int': 6527} |
| `chromeUtilityPssKb` | {'int': 6527} |
| `desktopPssKb` | {'int': 6527} |
| `hostPssKb` | {'int': 6527} |
| `kind` | {'str': 6527} |
| `memAvailableKb` | {'int': 6527} |
| `memTotalKb` | {'int': 6527} |
| `otherPssKb` | {'int': 6527} |
| `processes` | {'int': 6527} |
| `pssFallbackProcesses` | {'int': 6527} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6527} |
| `boundedLogPssKb` | {'int': 6527} |
| `boxNodeOtherPssKb` | {'int': 6527} |
| `cookiePersistPssKb` | {'int': 6527} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6527} |
| `execDaemonWindowProcesses` | {'int': 6527} |
| `execDaemonWindowPssKb` | {'int': 6527} |
| `kind` | {'str': 6527} |
| `playwrightServerPssKb` | {'int': 6527} |
| `playwrightWorkerPssKb` | {'int': 6527} |
| `sandHostPssKb` | {'int': 6527} |
| `sessionSyncPssKb` | {'int': 6527} |
| `supervisorPssKb` | {'int': 6527} |
| `uaGovernorPssKb` | {'int': 6527} |
| `unrecognizedNodeProcesses` | {'int': 6527} |
| `unrecognizedNodePssKb` | {'int': 6527} |
| `webBotAuthPssKb` | {'int': 6527} |
| `windowRouterPssKb` | {'int': 6527} |
| `xfcePanelPssKb` | {'int': 6527} |
| `xvfbPssKb` | {'int': 6527} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1450} |
| `kind` | {'str': 1450} |
| `source` | {'str': 1450} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6527 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

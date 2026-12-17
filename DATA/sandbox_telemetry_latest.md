# sandbox_telemetry_parse — 2026-12-17 15:58:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4896599 lines=10634
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4774 |
| `process_role_sample` | 4774 |
| `store_fuse_start` | 1076 |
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
| `chromeBrowserPssKb` | {'int': 4774} |
| `chromeGpuPssKb` | {'int': 4774} |
| `chromeOtherPssKb` | {'int': 4774} |
| `chromeProcesses` | {'int': 4774} |
| `chromeProfiles` | {'int': 4774} |
| `chromeRendererMaxPssKb` | {'int': 4774} |
| `chromeRendererPssKb` | {'int': 4774} |
| `chromeRenderers` | {'int': 4774} |
| `chromeTabs` | {'int': 4774} |
| `chromeTabsProbedProfiles` | {'int': 4774} |
| `chromeUtilityPssKb` | {'int': 4774} |
| `desktopPssKb` | {'int': 4774} |
| `hostPssKb` | {'int': 4774} |
| `kind` | {'str': 4774} |
| `memAvailableKb` | {'int': 4774} |
| `memTotalKb` | {'int': 4774} |
| `otherPssKb` | {'int': 4774} |
| `processes` | {'int': 4774} |
| `pssFallbackProcesses` | {'int': 4774} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4774} |
| `boundedLogPssKb` | {'int': 4774} |
| `boxNodeOtherPssKb` | {'int': 4774} |
| `cookiePersistPssKb` | {'int': 4774} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4774} |
| `execDaemonWindowProcesses` | {'int': 4774} |
| `execDaemonWindowPssKb` | {'int': 4774} |
| `kind` | {'str': 4774} |
| `playwrightServerPssKb` | {'int': 4774} |
| `playwrightWorkerPssKb` | {'int': 4774} |
| `sandHostPssKb` | {'int': 4774} |
| `sessionSyncPssKb` | {'int': 4774} |
| `supervisorPssKb` | {'int': 4774} |
| `uaGovernorPssKb` | {'int': 4774} |
| `unrecognizedNodeProcesses` | {'int': 4774} |
| `unrecognizedNodePssKb` | {'int': 4774} |
| `webBotAuthPssKb` | {'int': 4774} |
| `windowRouterPssKb` | {'int': 4774} |
| `xfcePanelPssKb` | {'int': 4774} |
| `xvfbPssKb` | {'int': 4774} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1076} |
| `kind` | {'str': 1076} |
| `source` | {'str': 1076} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4774 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

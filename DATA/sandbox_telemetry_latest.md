# sandbox_telemetry_parse — 2026-12-18 21:13:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6145715 lines=13338
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5994 |
| `process_role_sample` | 5994 |
| `store_fuse_start` | 1340 |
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
| `chromeBrowserPssKb` | {'int': 5994} |
| `chromeGpuPssKb` | {'int': 5994} |
| `chromeOtherPssKb` | {'int': 5994} |
| `chromeProcesses` | {'int': 5994} |
| `chromeProfiles` | {'int': 5994} |
| `chromeRendererMaxPssKb` | {'int': 5994} |
| `chromeRendererPssKb` | {'int': 5994} |
| `chromeRenderers` | {'int': 5994} |
| `chromeTabs` | {'int': 5994} |
| `chromeTabsProbedProfiles` | {'int': 5994} |
| `chromeUtilityPssKb` | {'int': 5994} |
| `desktopPssKb` | {'int': 5994} |
| `hostPssKb` | {'int': 5994} |
| `kind` | {'str': 5994} |
| `memAvailableKb` | {'int': 5994} |
| `memTotalKb` | {'int': 5994} |
| `otherPssKb` | {'int': 5994} |
| `processes` | {'int': 5994} |
| `pssFallbackProcesses` | {'int': 5994} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5994} |
| `boundedLogPssKb` | {'int': 5994} |
| `boxNodeOtherPssKb` | {'int': 5994} |
| `cookiePersistPssKb` | {'int': 5994} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5994} |
| `execDaemonWindowProcesses` | {'int': 5994} |
| `execDaemonWindowPssKb` | {'int': 5994} |
| `kind` | {'str': 5994} |
| `playwrightServerPssKb` | {'int': 5994} |
| `playwrightWorkerPssKb` | {'int': 5994} |
| `sandHostPssKb` | {'int': 5994} |
| `sessionSyncPssKb` | {'int': 5994} |
| `supervisorPssKb` | {'int': 5994} |
| `uaGovernorPssKb` | {'int': 5994} |
| `unrecognizedNodeProcesses` | {'int': 5994} |
| `unrecognizedNodePssKb` | {'int': 5994} |
| `webBotAuthPssKb` | {'int': 5994} |
| `windowRouterPssKb` | {'int': 5994} |
| `xfcePanelPssKb` | {'int': 5994} |
| `xvfbPssKb` | {'int': 5994} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1340} |
| `kind` | {'str': 1340} |
| `source` | {'str': 1340} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5994 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

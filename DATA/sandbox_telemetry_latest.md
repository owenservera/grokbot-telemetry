# sandbox_telemetry_parse — 2026-12-17 08:38:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4560168 lines=9914
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4446 |
| `process_role_sample` | 4446 |
| `store_fuse_start` | 1012 |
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
| `chromeBrowserPssKb` | {'int': 4446} |
| `chromeGpuPssKb` | {'int': 4446} |
| `chromeOtherPssKb` | {'int': 4446} |
| `chromeProcesses` | {'int': 4446} |
| `chromeProfiles` | {'int': 4446} |
| `chromeRendererMaxPssKb` | {'int': 4446} |
| `chromeRendererPssKb` | {'int': 4446} |
| `chromeRenderers` | {'int': 4446} |
| `chromeTabs` | {'int': 4446} |
| `chromeTabsProbedProfiles` | {'int': 4446} |
| `chromeUtilityPssKb` | {'int': 4446} |
| `desktopPssKb` | {'int': 4446} |
| `hostPssKb` | {'int': 4446} |
| `kind` | {'str': 4446} |
| `memAvailableKb` | {'int': 4446} |
| `memTotalKb` | {'int': 4446} |
| `otherPssKb` | {'int': 4446} |
| `processes` | {'int': 4446} |
| `pssFallbackProcesses` | {'int': 4446} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4446} |
| `boundedLogPssKb` | {'int': 4446} |
| `boxNodeOtherPssKb` | {'int': 4446} |
| `cookiePersistPssKb` | {'int': 4446} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4446} |
| `execDaemonWindowProcesses` | {'int': 4446} |
| `execDaemonWindowPssKb` | {'int': 4446} |
| `kind` | {'str': 4446} |
| `playwrightServerPssKb` | {'int': 4446} |
| `playwrightWorkerPssKb` | {'int': 4446} |
| `sandHostPssKb` | {'int': 4446} |
| `sessionSyncPssKb` | {'int': 4446} |
| `supervisorPssKb` | {'int': 4446} |
| `uaGovernorPssKb` | {'int': 4446} |
| `unrecognizedNodeProcesses` | {'int': 4446} |
| `unrecognizedNodePssKb` | {'int': 4446} |
| `webBotAuthPssKb` | {'int': 4446} |
| `windowRouterPssKb` | {'int': 4446} |
| `xfcePanelPssKb` | {'int': 4446} |
| `xvfbPssKb` | {'int': 4446} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1012} |
| `kind` | {'str': 1012} |
| `source` | {'str': 1012} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4446 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

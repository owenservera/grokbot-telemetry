# sandbox_telemetry_parse — 2026-12-18 06:09:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5525519 lines=11986
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5388 |
| `process_role_sample` | 5388 |
| `store_fuse_start` | 1200 |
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
| `chromeBrowserPssKb` | {'int': 5388} |
| `chromeGpuPssKb` | {'int': 5388} |
| `chromeOtherPssKb` | {'int': 5388} |
| `chromeProcesses` | {'int': 5388} |
| `chromeProfiles` | {'int': 5388} |
| `chromeRendererMaxPssKb` | {'int': 5388} |
| `chromeRendererPssKb` | {'int': 5388} |
| `chromeRenderers` | {'int': 5388} |
| `chromeTabs` | {'int': 5388} |
| `chromeTabsProbedProfiles` | {'int': 5388} |
| `chromeUtilityPssKb` | {'int': 5388} |
| `desktopPssKb` | {'int': 5388} |
| `hostPssKb` | {'int': 5388} |
| `kind` | {'str': 5388} |
| `memAvailableKb` | {'int': 5388} |
| `memTotalKb` | {'int': 5388} |
| `otherPssKb` | {'int': 5388} |
| `processes` | {'int': 5388} |
| `pssFallbackProcesses` | {'int': 5388} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5388} |
| `boundedLogPssKb` | {'int': 5388} |
| `boxNodeOtherPssKb` | {'int': 5388} |
| `cookiePersistPssKb` | {'int': 5388} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5388} |
| `execDaemonWindowProcesses` | {'int': 5388} |
| `execDaemonWindowPssKb` | {'int': 5388} |
| `kind` | {'str': 5388} |
| `playwrightServerPssKb` | {'int': 5388} |
| `playwrightWorkerPssKb` | {'int': 5388} |
| `sandHostPssKb` | {'int': 5388} |
| `sessionSyncPssKb` | {'int': 5388} |
| `supervisorPssKb` | {'int': 5388} |
| `uaGovernorPssKb` | {'int': 5388} |
| `unrecognizedNodeProcesses` | {'int': 5388} |
| `unrecognizedNodePssKb` | {'int': 5388} |
| `webBotAuthPssKb` | {'int': 5388} |
| `windowRouterPssKb` | {'int': 5388} |
| `xfcePanelPssKb` | {'int': 5388} |
| `xvfbPssKb` | {'int': 5388} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1200} |
| `kind` | {'str': 1200} |
| `source` | {'str': 1200} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5388 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

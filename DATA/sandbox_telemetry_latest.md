# sandbox_telemetry_parse — 2026-12-17 23:48:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5244741 lines=11385
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5113 |
| `process_role_sample` | 5113 |
| `store_fuse_start` | 1149 |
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
| `chromeBrowserPssKb` | {'int': 5113} |
| `chromeGpuPssKb` | {'int': 5113} |
| `chromeOtherPssKb` | {'int': 5113} |
| `chromeProcesses` | {'int': 5113} |
| `chromeProfiles` | {'int': 5113} |
| `chromeRendererMaxPssKb` | {'int': 5113} |
| `chromeRendererPssKb` | {'int': 5113} |
| `chromeRenderers` | {'int': 5113} |
| `chromeTabs` | {'int': 5113} |
| `chromeTabsProbedProfiles` | {'int': 5113} |
| `chromeUtilityPssKb` | {'int': 5113} |
| `desktopPssKb` | {'int': 5113} |
| `hostPssKb` | {'int': 5113} |
| `kind` | {'str': 5113} |
| `memAvailableKb` | {'int': 5113} |
| `memTotalKb` | {'int': 5113} |
| `otherPssKb` | {'int': 5113} |
| `processes` | {'int': 5113} |
| `pssFallbackProcesses` | {'int': 5113} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5113} |
| `boundedLogPssKb` | {'int': 5113} |
| `boxNodeOtherPssKb` | {'int': 5113} |
| `cookiePersistPssKb` | {'int': 5113} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5113} |
| `execDaemonWindowProcesses` | {'int': 5113} |
| `execDaemonWindowPssKb` | {'int': 5113} |
| `kind` | {'str': 5113} |
| `playwrightServerPssKb` | {'int': 5113} |
| `playwrightWorkerPssKb` | {'int': 5113} |
| `sandHostPssKb` | {'int': 5113} |
| `sessionSyncPssKb` | {'int': 5113} |
| `supervisorPssKb` | {'int': 5113} |
| `uaGovernorPssKb` | {'int': 5113} |
| `unrecognizedNodeProcesses` | {'int': 5113} |
| `unrecognizedNodePssKb` | {'int': 5113} |
| `webBotAuthPssKb` | {'int': 5113} |
| `windowRouterPssKb` | {'int': 5113} |
| `xfcePanelPssKb` | {'int': 5113} |
| `xvfbPssKb` | {'int': 5113} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1149} |
| `kind` | {'str': 1149} |
| `source` | {'str': 1149} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5113 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

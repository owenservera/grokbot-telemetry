# sandbox_telemetry_parse — 2026-12-14 23:26:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2024260 lines=4457
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1976 |
| `process_role_sample` | 1976 |
| `store_fuse_start` | 497 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1976} |
| `chromeGpuPssKb` | {'int': 1976} |
| `chromeOtherPssKb` | {'int': 1976} |
| `chromeProcesses` | {'int': 1976} |
| `chromeProfiles` | {'int': 1976} |
| `chromeRendererMaxPssKb` | {'int': 1976} |
| `chromeRendererPssKb` | {'int': 1976} |
| `chromeRenderers` | {'int': 1976} |
| `chromeTabs` | {'int': 1976} |
| `chromeTabsProbedProfiles` | {'int': 1976} |
| `chromeUtilityPssKb` | {'int': 1976} |
| `desktopPssKb` | {'int': 1976} |
| `hostPssKb` | {'int': 1976} |
| `kind` | {'str': 1976} |
| `memAvailableKb` | {'int': 1976} |
| `memTotalKb` | {'int': 1976} |
| `otherPssKb` | {'int': 1976} |
| `processes` | {'int': 1976} |
| `pssFallbackProcesses` | {'int': 1976} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1976} |
| `boundedLogPssKb` | {'int': 1976} |
| `boxNodeOtherPssKb` | {'int': 1976} |
| `cookiePersistPssKb` | {'int': 1976} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1976} |
| `execDaemonWindowProcesses` | {'int': 1976} |
| `execDaemonWindowPssKb` | {'int': 1976} |
| `kind` | {'str': 1976} |
| `playwrightServerPssKb` | {'int': 1976} |
| `playwrightWorkerPssKb` | {'int': 1976} |
| `sandHostPssKb` | {'int': 1976} |
| `sessionSyncPssKb` | {'int': 1976} |
| `supervisorPssKb` | {'int': 1976} |
| `uaGovernorPssKb` | {'int': 1976} |
| `unrecognizedNodeProcesses` | {'int': 1976} |
| `unrecognizedNodePssKb` | {'int': 1976} |
| `webBotAuthPssKb` | {'int': 1976} |
| `windowRouterPssKb` | {'int': 1976} |
| `xfcePanelPssKb` | {'int': 1976} |
| `xvfbPssKb` | {'int': 1976} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 497} |
| `kind` | {'str': 497} |
| `source` | {'str': 497} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1976 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

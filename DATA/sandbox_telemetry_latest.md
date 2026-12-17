# sandbox_telemetry_parse — 2026-12-17 20:35:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5104063 lines=11082
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4976 |
| `process_role_sample` | 4976 |
| `store_fuse_start` | 1120 |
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
| `chromeBrowserPssKb` | {'int': 4976} |
| `chromeGpuPssKb` | {'int': 4976} |
| `chromeOtherPssKb` | {'int': 4976} |
| `chromeProcesses` | {'int': 4976} |
| `chromeProfiles` | {'int': 4976} |
| `chromeRendererMaxPssKb` | {'int': 4976} |
| `chromeRendererPssKb` | {'int': 4976} |
| `chromeRenderers` | {'int': 4976} |
| `chromeTabs` | {'int': 4976} |
| `chromeTabsProbedProfiles` | {'int': 4976} |
| `chromeUtilityPssKb` | {'int': 4976} |
| `desktopPssKb` | {'int': 4976} |
| `hostPssKb` | {'int': 4976} |
| `kind` | {'str': 4976} |
| `memAvailableKb` | {'int': 4976} |
| `memTotalKb` | {'int': 4976} |
| `otherPssKb` | {'int': 4976} |
| `processes` | {'int': 4976} |
| `pssFallbackProcesses` | {'int': 4976} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4976} |
| `boundedLogPssKb` | {'int': 4976} |
| `boxNodeOtherPssKb` | {'int': 4976} |
| `cookiePersistPssKb` | {'int': 4976} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4976} |
| `execDaemonWindowProcesses` | {'int': 4976} |
| `execDaemonWindowPssKb` | {'int': 4976} |
| `kind` | {'str': 4976} |
| `playwrightServerPssKb` | {'int': 4976} |
| `playwrightWorkerPssKb` | {'int': 4976} |
| `sandHostPssKb` | {'int': 4976} |
| `sessionSyncPssKb` | {'int': 4976} |
| `supervisorPssKb` | {'int': 4976} |
| `uaGovernorPssKb` | {'int': 4976} |
| `unrecognizedNodeProcesses` | {'int': 4976} |
| `unrecognizedNodePssKb` | {'int': 4976} |
| `webBotAuthPssKb` | {'int': 4976} |
| `windowRouterPssKb` | {'int': 4976} |
| `xfcePanelPssKb` | {'int': 4976} |
| `xvfbPssKb` | {'int': 4976} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1120} |
| `kind` | {'str': 1120} |
| `source` | {'str': 1120} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4976 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

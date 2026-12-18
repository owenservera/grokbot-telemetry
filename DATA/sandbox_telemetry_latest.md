# sandbox_telemetry_parse — 2026-12-18 02:35:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5363346 lines=11638
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5229 |
| `process_role_sample` | 5229 |
| `store_fuse_start` | 1170 |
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
| `chromeBrowserPssKb` | {'int': 5229} |
| `chromeGpuPssKb` | {'int': 5229} |
| `chromeOtherPssKb` | {'int': 5229} |
| `chromeProcesses` | {'int': 5229} |
| `chromeProfiles` | {'int': 5229} |
| `chromeRendererMaxPssKb` | {'int': 5229} |
| `chromeRendererPssKb` | {'int': 5229} |
| `chromeRenderers` | {'int': 5229} |
| `chromeTabs` | {'int': 5229} |
| `chromeTabsProbedProfiles` | {'int': 5229} |
| `chromeUtilityPssKb` | {'int': 5229} |
| `desktopPssKb` | {'int': 5229} |
| `hostPssKb` | {'int': 5229} |
| `kind` | {'str': 5229} |
| `memAvailableKb` | {'int': 5229} |
| `memTotalKb` | {'int': 5229} |
| `otherPssKb` | {'int': 5229} |
| `processes` | {'int': 5229} |
| `pssFallbackProcesses` | {'int': 5229} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5229} |
| `boundedLogPssKb` | {'int': 5229} |
| `boxNodeOtherPssKb` | {'int': 5229} |
| `cookiePersistPssKb` | {'int': 5229} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5229} |
| `execDaemonWindowProcesses` | {'int': 5229} |
| `execDaemonWindowPssKb` | {'int': 5229} |
| `kind` | {'str': 5229} |
| `playwrightServerPssKb` | {'int': 5229} |
| `playwrightWorkerPssKb` | {'int': 5229} |
| `sandHostPssKb` | {'int': 5229} |
| `sessionSyncPssKb` | {'int': 5229} |
| `supervisorPssKb` | {'int': 5229} |
| `uaGovernorPssKb` | {'int': 5229} |
| `unrecognizedNodeProcesses` | {'int': 5229} |
| `unrecognizedNodePssKb` | {'int': 5229} |
| `webBotAuthPssKb` | {'int': 5229} |
| `windowRouterPssKb` | {'int': 5229} |
| `xfcePanelPssKb` | {'int': 5229} |
| `xvfbPssKb` | {'int': 5229} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1170} |
| `kind` | {'str': 1170} |
| `source` | {'str': 1170} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5229 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-16 18:57:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3921890 lines=8546
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3824 |
| `process_role_sample` | 3824 |
| `store_fuse_start` | 888 |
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
| `chromeBrowserPssKb` | {'int': 3824} |
| `chromeGpuPssKb` | {'int': 3824} |
| `chromeOtherPssKb` | {'int': 3824} |
| `chromeProcesses` | {'int': 3824} |
| `chromeProfiles` | {'int': 3824} |
| `chromeRendererMaxPssKb` | {'int': 3824} |
| `chromeRendererPssKb` | {'int': 3824} |
| `chromeRenderers` | {'int': 3824} |
| `chromeTabs` | {'int': 3824} |
| `chromeTabsProbedProfiles` | {'int': 3824} |
| `chromeUtilityPssKb` | {'int': 3824} |
| `desktopPssKb` | {'int': 3824} |
| `hostPssKb` | {'int': 3824} |
| `kind` | {'str': 3824} |
| `memAvailableKb` | {'int': 3824} |
| `memTotalKb` | {'int': 3824} |
| `otherPssKb` | {'int': 3824} |
| `processes` | {'int': 3824} |
| `pssFallbackProcesses` | {'int': 3824} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3824} |
| `boundedLogPssKb` | {'int': 3824} |
| `boxNodeOtherPssKb` | {'int': 3824} |
| `cookiePersistPssKb` | {'int': 3824} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3824} |
| `execDaemonWindowProcesses` | {'int': 3824} |
| `execDaemonWindowPssKb` | {'int': 3824} |
| `kind` | {'str': 3824} |
| `playwrightServerPssKb` | {'int': 3824} |
| `playwrightWorkerPssKb` | {'int': 3824} |
| `sandHostPssKb` | {'int': 3824} |
| `sessionSyncPssKb` | {'int': 3824} |
| `supervisorPssKb` | {'int': 3824} |
| `uaGovernorPssKb` | {'int': 3824} |
| `unrecognizedNodeProcesses` | {'int': 3824} |
| `unrecognizedNodePssKb` | {'int': 3824} |
| `webBotAuthPssKb` | {'int': 3824} |
| `windowRouterPssKb` | {'int': 3824} |
| `xfcePanelPssKb` | {'int': 3824} |
| `xvfbPssKb` | {'int': 3824} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 888} |
| `kind` | {'str': 888} |
| `source` | {'str': 888} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3824 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
